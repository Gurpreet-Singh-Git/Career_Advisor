AI-Based Career Guidance System (India-Specific)

1. Purpose of the System
The purpose of this system is to provide ethical, explainable, and India-specific AI-based career guidance to students, especially from tier-2, tier-3, and rural regions, by helping them identify the top three most suitable career paths based on their readiness, interests, skills, education, and location.

The system focuses on guidance, not decision enforcement, ensuring user control and transparency.

2. Target Users
- School students (Class 10–12)
- Undergraduate students
- Students from tier-2, tier-3, and rural India
- Users with limited access to professional career counseling

3. Functional Requirements

FR-1: Intent Detection
The system shall detect whether the user:
- Is exploring career options
- Is confused or unsure
- Is ready for personalized guidance

FR-2: Discovery Mode
The system shall provide general career information without collecting personal data when the user is not ready for personalization.

FR-3: User Consent Handling
The system shall collect personal information only after explicit user consent.

FR-4: Structured Data Collection
The system shall collect the following user inputs through a guided form:
- Education background
- Skills
- Interests
- Geographic location

FR-5: Input Validation
The system shall validate all inputs and request corrections if data is missing or invalid.

FR-6: Career Ranking Engine
The system shall rank career options using an ML-based or weighted scoring model and output the top three most suitable career paths.

FR-7: Explainable Recommendations
The system shall explain why each career option is recommended in a clear and understandable manner.

FR-8: User Control & Exit
The system shall allow users to:
- Ask follow-up questions
- Explore alternatives
- Exit the system at any time

4. Non-Functional Requirements

NFR-1: Ethical AI Usage
- No forced decisions or guarantees
- Transparent reasoning
- User consent at every personalization step

NFR-2: Performance
- Fast response time for intent detection and ranking
- LLM usage optimized to reduce latency

NFR-3: Scalability
- Modular architecture suitable for cloud deployment
- Capable of supporting a large number of users

NFR-4: Security & Privacy
- Temporary storage of user data
- No permanent storage without consent
- Secure API handling

NFR-5: Maintainability
- Clean separation between NLP, ML, and LLM layers
- Easy to update career rules and datasets

5. Technical Requirements

Backend
- Python
- Flask / FastAPI

NLP & ML
- Rule-based NLP
- Optional ML models using Scikit-learn

LLM Integration
- OpenAI API or AWS Bedrock
- Used only for explanations and discovery mode

Data Storage
- JSON / CSV (initial phase)
- Optional: SQLite / MongoDB (future)

6. Platform & Deployment Requirements (Conceptual)
- Cloud-ready architecture
- Compatible with AWS services:
  - AWS S3 (frontend/static files)
  - AWS EC2 / Lambda (backend)
  - AWS Bedrock (LLM)
  - AWS DynamoDB / S3 (storage)
- AWS Free Tier can be used during prototype development.

7. Constraints & Assumptions
- No coding required in Phase-1
- Career datasets are rule-based initially
- LLM is not used for decision-making
- Internet access required for LLM APIs

8. Future Enhancements (Out of Scope for Phase-1)
- Indic language support
- Mobile application
- Integration with government career schemes
- Advanced ML models with real-world data

9. Success Criteria
The system will be considered successful if:
- Users receive clear and explainable career guidance
- Ethical AI principles are followed
- The solution is feasible beyond the hackathon
