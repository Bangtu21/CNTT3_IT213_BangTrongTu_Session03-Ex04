1. Sơ đồ ASCII luồng ETL
                    CV văn bản thô
                         │
                         ▼
              ┌─────────────────────┐
              │ CandidateETLService │
              │ processResume()     │
              └──────────┬──────────┘
                         │
                         │ EXTRACT
                         ▼
                ┌─────────────────┐
                │   resumeText    │
                │  Văn bản CV thô  │
                └────────┬────────┘
                         │
                         │ TRANSFORM
                         ▼
                ┌─────────────────┐
                │    ChatModel     │
                │       +         │
                │ BeanOutput       │
                │ Converter        │
                └────────┬────────┘
                         │
                         ▼
              CandidateExtraction
              ┌────────────────────┐
              │ fullName           │
              │ phone              │
              │ email              │
              │ skills             │
              │ yearsExperience    │
              └──────────┬─────────┘
                         │
                         │ VALIDATION
                         ▼
              ┌────────────────────┐
              │ Kiểm tra nghiệp vụ │
              │ - Name không rỗng  │
              │ - Email hợp lệ     │
              │ - Experience >= 0  │
              └──────────┬─────────┘
                         │
                  Validation OK
                         │
                         ▼
              ┌────────────────────┐
              │   Candidate Entity │
              └──────────┬─────────┘
                         │
                         │ LOAD
                         ▼
              ┌────────────────────┐
              │ CandidateRepository│
              │     save()         │
              └──────────┬─────────┘
                         │
                         ▼
                 ┌──────────────┐
                 │ SQL Database │
                 └──────────────┘
2. Phân tích trade-off chuyên sâu về @Transactional khi kết hợp với các cuộc gọi API mạng (LLM Call):
- Khi kết hợp @Transactional với việc gọi API LLM thông qua ChatModel, có hai cách thiết kế. Cách thứ nhất là đặt lệnh gọi LLM bên trong phương thức có @Transactional. Ưu điểm của cách này là code đơn giản và các thao tác với cơ sở dữ liệu được thực hiện trong cùng một transaction nên có thể rollback khi xảy ra lỗi. Tuy nhiên, nhược điểm lớn là cuộc gọi LLM là một network call có thể mất nhiều giây, thậm chí hàng chục giây. Trong thời gian chờ LLM, transaction có thể vẫn tồn tại và connection database có thể bị giữ, gây lãng phí tài nguyên và làm tăng nguy cơ cạn connection pool khi có nhiều CV được xử lý đồng thời. Ngoài ra, nếu LLM gọi thành công nhưng thao tác lưu database thất bại thì @Transactional chỉ rollback được các thay đổi trong database, không thể rollback lại lời gọi API LLM.

3. Mã nguồn Java hoàn chỉnh:
3.1. CandidateExtraction
import java.util.List;

public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        int yearsExperience
) {
}

3.2. Entity Candidate
package com.rikkei.hr.entity;

import jakarta.persistence.*;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    private String phone;

    @Column(nullable = false, unique = true)
    private String email;

    @ElementCollection
    @CollectionTable(
            name = "candidate_skills",
            joinColumns = @JoinColumn(name = "candidate_id")
    )
    @Column(name = "skill")
    private List<String> skills = new ArrayList<>();

    @Column(nullable = false)
    private int yearsExperience;

    public Candidate() {
    }

    public Candidate(
            String fullName,
            String phone,
            String email,
            List<String> skills,
            int yearsExperience
    ) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.skills = skills;
        this.yearsExperience = yearsExperience;
    }

    public Long getId() {
        return id;
    }

    public String getFullName() {
        return fullName;
    }

    public String getPhone() {
        return phone;
    }

    public String getEmail() {
        return email;
    }

    public List<String> getSkills() {
        return skills;
    }

    public int getYearsExperience() {
        return yearsExperience;
    }
}

3.3. CandidateRepository
package com.rikkei.hr.repository;

import com.rikkei.hr.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;

public interface CandidateRepository
        extends JpaRepository<Candidate, Long> {

    boolean existsByEmail(String email);
}

3.4. CandidateETLService
package com.rikkei.hr.service;

import com.rikkei.hr.dto.CandidateExtraction;
import com.rikkei.hr.entity.Candidate;
import com.rikkei.hr.repository.CandidateRepository;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    public CandidateETLService(
            ChatModel chatModel,
            CandidateRepository candidateRepository
    ) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    public Candidate processResume(String resumeText) {
        if (resumeText == null || resumeText.isBlank()) {
            throw new IllegalArgumentException(
                    "Resume text must not be empty"
            );
        }

        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(
                        CandidateExtraction.class
                );

        String promptText = """
                Bạn là AI chuyên phân tích CV ứng viên.

                Hãy trích xuất các thông tin:
                - fullName
                - phone
                - email
                - skills
                - yearsExperience

                CV:
                %s

                %s
                """.formatted(
                        resumeText,
                        converter.getFormatInstructions()
                );

        String aiResponse = chatModel
                .call(new Prompt(promptText))
                .getResult()
                .getOutput()
                .getText();

        CandidateExtraction extraction =
                converter.convert(aiResponse);

        if (extraction == null) {
            throw new IllegalArgumentException(
                    "Cannot extract candidate information"
            );
        }
        return saveCandidate(extraction);
    }

    @Transactional
    protected Candidate saveCandidate(
            CandidateExtraction extraction
    ) {

        // Validation 1:
        // Họ tên không được trống
        if (extraction.fullName() == null
                || extraction.fullName().isBlank()) {

            throw new IllegalArgumentException(
                    "Full name must not be empty"
            );
        }

        // Validation 2:
        // Email phải đúng định dạng
        if (extraction.email() == null
                || !extraction.email().matches(
                "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$")) {

            throw new IllegalArgumentException(
                    "Invalid email"
            );
        }

        // Validation 3:
        // Số năm kinh nghiệm >= 0
        if (extraction.yearsExperience() < 0) {

            throw new IllegalArgumentException(
                    "Years experience must be >= 0"
            );
        }

        // Validation 4:
        // Không cho phép email trùng
        if (candidateRepository.existsByEmail(
                extraction.email())) {

            throw new IllegalArgumentException(
                    "Email already exists"
            );
        }

        Candidate candidate = new Candidate(
                extraction.fullName(),
                extraction.phone(),
                extraction.email(),
                extraction.skills(),
                extraction.yearsExperience()
        );

        return candidateRepository.save(candidate);
    }
}

4. Minh chứng chạy thực tế
- prompt trích xuất:
Bạn là AI chuyên phân tích CV ứng viên.

Hãy trích xuất các thông tin:
- fullName
- phone
- email
- skills
- yearsExperience

CV:

Nguyễn Văn An
Email: nguyenvanan@gmail.com
Phone: 0901234567

Có 3 năm kinh nghiệm phát triển Java Backend.

Kỹ năng:
Java, Spring Boot, SQL, Docker, Git.

--- Ai trả về
{
  "fullName": "Nguyễn Văn An",
  "phone": "0901234567",
  "email": "nguyenvanan@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "SQL",
    "Docker",
    "Git"
  ],
  "yearsExperience": 3
}
