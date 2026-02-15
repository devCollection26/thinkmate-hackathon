# ThinkMate - Design Document

## System Architecture Overview

ThinkMate follows a modular architecture with clear separation between frontend, backend, AI processing, and speech services. The system is designed for scalability, maintainability, and easy integration of different AI models and speech services.

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend Layer                          │
│                    (Streamlit UI)                           │
│  - Forms & Input Controls                                   │
│  - Microphone Input                                         │
│  - Real-time Feedback Display                               │
└─────────────────────────────────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     Backend Layer                           │
│                   (Python FastAPI)                          │
│  - API Endpoints                                            │
│  - Business Logic                                           │
│  - Data Handling & Storage                                  │
│  - Session Management                                       │
└─────────────────────────────────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                ↓                       ↓
┌──────────────────────────┐  ┌──────────────────────────┐
│   AI/NLP Processing      │  │   Speech Processing      │
│                          │  │                          │
│  - LLM Integration       │  │  - Text-to-Speech        │
│  - Reasoning Evaluation  │  │    (gTTS/Polly/Azure)    │
│  - Confidence Scoring    │  │  - Speech-to-Text        │
│  - Prompt Engineering    │  │    (Whisper/Google/Azure)│
└──────────────────────────┘  └──────────────────────────┘
                │
                ↓
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                              │
│  - User Profiles                                            │
│  - Session History                                          │
│  - Question Bank                                            │
│  - Evaluation Metrics                                       │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Framework:** Streamlit
- **Purpose:** Rapid UI development with Python
- **Components:**
  - Interactive forms for subject/topic selection
  - Text input areas for written responses
  - Microphone input widget for voice responses
  - Real-time feedback display
  - Progress visualization
  - Session history viewer

### Backend
- **Language:** Python 3.10+
- **Framework:** FastAPI (for API endpoints)
- **Key Libraries:**
  - `pydantic` - Data validation
  - `sqlalchemy` - Database ORM
  - `python-multipart` - File upload handling
  - `python-jose` - JWT authentication
  - `passlib` - Password hashing

### AI/NLP Layer
- **LLM Options:**
  - GPT (OpenAI API)
  - Gemini (Google AI)
  - LLaMA (Meta)
  - Open-source alternatives (Mistral, Falcon)
- **Approach:** Prompt-based evaluation
- **Key Functions:**
  - Reasoning analysis
  - Confidence scoring
  - Misconception detection
  - Feedback generation

### Speech Processing
- **Text-to-Speech Options:**
  - gTTS (Google Text-to-Speech) - Free, basic
  - AWS Polly - High quality, multiple voices
  - Azure TTS - Neural voices, SSML support
  
- **Speech-to-Text Options:**
  - Whisper (OpenAI) - High accuracy, local/API
  - Google STT - Real-time streaming
  - Azure STT - Custom models support

### Data Storage
- **Database:** PostgreSQL (production) / SQLite (development)
- **Caching:** Redis (session data, temporary storage)
- **File Storage:** Local filesystem / S3 (audio files)

## Component Design

### 1. Frontend Layer (Streamlit)

#### Main Application Structure
```python
# app.py
- Session state management
- Page routing
- Authentication UI
- Main learning interface
```

#### Key Pages/Views
- **Login/Registration Page**
- **Dashboard** - Subject and topic selection
- **Learning Session** - Question and response interface
- **Feedback View** - Evaluation results and suggestions
- **Progress Tracker** - Historical performance
- **Settings** - Preferences and configurations

#### UI Components
- Subject dropdown selector
- Topic multi-select
- Text area for written responses
- Audio recorder widget (streamlit-audio-recorder)
- Feedback card component
- Progress charts (plotly/altair)
- Session timer

### 2. Backend Layer (Python + FastAPI)

#### API Structure
```
/api/v1/
├── /auth
│   ├── POST /register
│   ├── POST /login
│   └── POST /logout
├── /users
│   ├── GET /profile
│   └── PUT /profile
├── /subjects
│   ├── GET /list
│   └── GET /{subject_id}/topics
├── /sessions
│   ├── POST /start
│   ├── GET /{session_id}
│   ├── PUT /{session_id}/submit
│   └── GET /history
├── /questions
│   ├── GET /next
│   └── POST /evaluate
├── /speech
│   ├── POST /transcribe
│   └── POST /synthesize
└── /analytics
    ├── GET /progress
    └── GET /insights
```

#### Core Modules

**1. Authentication Module**
- User registration and login
- JWT token generation and validation
- Session management

**2. Question Engine**
- Question selection based on subject/topic
- Difficulty adaptation
- Question history tracking

**3. Evaluation Engine**
- LLM integration wrapper
- Prompt template management
- Response parsing and scoring

**4. Speech Service Manager**
- STT provider abstraction
- TTS provider abstraction
- Audio file handling

**5. Data Manager**
- Database operations
- CRUD operations for all entities
- Query optimization

### 3. AI/NLP Processing Layer

#### LLM Integration

**Provider Abstraction**
```python
class LLMProvider:
    - generate_question()
    - evaluate_response()
    - generate_feedback()
    - calculate_confidence()
```

**Supported Providers**
- OpenAI (GPT-3.5/GPT-4)
- Google (Gemini Pro)
- Anthropic (Claude)
- Local models (LLaMA via Ollama)

#### Prompt Engineering

**Question Generation Prompt**
```
Generate a {difficulty} level question on {topic} in {subject}.
Focus on conceptual understanding and reasoning.
```

**Evaluation Prompt**
```
Evaluate the following student response:
Question: {question}
Student Answer: {answer}

Assess:
1. Reasoning quality (logical flow, completeness)
2. Conceptual understanding
3. Clarity of explanation
4. Confidence level
5. Misconceptions (if any)

Provide:
- Score (0-100)
- Detailed feedback
- Suggestions for improvement
```

#### Confidence Scoring Algorithm
- Analyze language certainty markers
- Evaluate explanation completeness
- Assess logical coherence
- Detect hedging phrases
- Output: 0-100 confidence score

### 4. Speech Processing Layer

#### Speech-to-Text Pipeline
```
Audio Input → Format Validation → STT Service → 
Text Output → Confidence Check → Return/Retry
```

**Implementation Options:**
- **Whisper:** Best for offline/privacy, high accuracy
- **Google STT:** Real-time streaming, good for live interaction
- **Azure STT:** Custom models, pronunciation assessment

#### Text-to-Speech Pipeline
```
Text Input → Language Detection → TTS Service → 
Audio Generation → Format Conversion → Output
```

**Implementation Options:**
- **gTTS:** Simple, free, good for MVP
- **AWS Polly:** Neural voices, SSML support
- **Azure TTS:** Emotional styles, custom voices

### 5. Data Layer

#### Database Schema

**Users Table**
```sql
- user_id (PK)
- username
- email
- password_hash
- created_at
- last_login
```

**Subjects Table**
```sql
- subject_id (PK)
- name
- description
- icon
```

**Topics Table**
```sql
- topic_id (PK)
- subject_id (FK)
- name
- difficulty_level
- prerequisites
```

**Sessions Table**
```sql
- session_id (PK)
- user_id (FK)
- subject_id (FK)
- topic_id (FK)
- start_time
- end_time
- mode (learning/exam_prep)
```

**Questions Table**
```sql
- question_id (PK)
- topic_id (FK)
- question_text
- difficulty
- question_type
- metadata (JSON)
```

**Responses Table**
```sql
- response_id (PK)
- session_id (FK)
- question_id (FK)
- user_response
- response_type (text/voice)
- audio_file_path
- submitted_at
```

**Evaluations Table**
```sql
- evaluation_id (PK)
- response_id (FK)
- reasoning_score
- clarity_score
- confidence_score
- overall_score
- feedback_text
- suggestions (JSON)
- evaluated_at
```

## System Workflows

### 1. User Registration & Login Flow
```
User → Enter credentials → Backend validates → 
Generate JWT → Store session → Redirect to dashboard
```

### 2. Learning Session Flow
```
1. User selects subject and topic
2. System generates/retrieves question
3. User responds (text or voice)
4. If voice: STT converts to text
5. Backend sends to LLM for evaluation
6. LLM analyzes reasoning and generates feedback
7. System calculates scores
8. Display feedback to user
9. Store evaluation in database
10. Offer next question or end session
```

### 3. Voice Response Flow
```
User clicks record → Audio captured → 
Upload to backend → STT processing → 
Text extracted → Continue with evaluation flow
```

### 4. Feedback Generation Flow
```
User response → LLM evaluation → 
Parse evaluation results → 
Calculate scores → Generate feedback text → 
Optional: TTS for audio feedback → Display to user
```

## Configuration Management

### Environment Variables
```
# LLM Configuration
LLM_PROVIDER=openai|gemini|llama
OPENAI_API_KEY=xxx
GEMINI_API_KEY=xxx

# Speech Services
STT_PROVIDER=whisper|google|azure
TTS_PROVIDER=gtts|polly|azure
AZURE_SPEECH_KEY=xxx
AWS_ACCESS_KEY=xxx

# Database
DATABASE_URL=postgresql://...
REDIS_URL=redis://...

# Application
SECRET_KEY=xxx
DEBUG=false
LOG_LEVEL=info
```

### Provider Configuration
```python
# config/providers.py
LLM_CONFIGS = {
    'openai': {'model': 'gpt-4', 'temperature': 0.7},
    'gemini': {'model': 'gemini-pro', 'temperature': 0.7},
    'llama': {'model': 'llama2-70b', 'temperature': 0.7}
}

STT_CONFIGS = {
    'whisper': {'model': 'base', 'language': 'en'},
    'google': {'language_code': 'en-US'},
    'azure': {'language': 'en-US'}
}
```

## Security Considerations

### Authentication & Authorization
- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control (student, teacher, admin)
- Session timeout and refresh tokens

### Data Protection
- Encrypt sensitive data at rest
- HTTPS for all communications
- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- XSS protection

### Privacy
- Audio files encrypted and auto-deleted after processing
- User data anonymization option
- GDPR compliance (data export, deletion)
- Minimal data collection

## Performance Optimization

### Caching Strategy
- Redis for session data
- LLM response caching for common questions
- Static asset caching
- Database query result caching

### Async Processing
- Async API endpoints for I/O operations
- Background tasks for audio processing
- Queue system for LLM requests (Celery)

### Load Balancing
- Horizontal scaling for backend services
- CDN for static assets
- Database read replicas

## Monitoring & Logging

### Logging
- Application logs (INFO, WARNING, ERROR)
- API request/response logs
- LLM interaction logs
- User activity logs

### Metrics
- Response time monitoring
- LLM API usage and costs
- Speech service usage
- Error rates
- User engagement metrics

### Tools
- Logging: Python logging / Loguru
- Monitoring: Prometheus + Grafana
- Error tracking: Sentry
- Analytics: Custom dashboard

## Deployment Architecture

### Development Environment
- Local Streamlit server
- SQLite database
- Mock LLM responses (for testing)
- Local file storage

### Production Environment
- Docker containers
- Kubernetes orchestration
- PostgreSQL cluster
- Redis cluster
- S3 for file storage
- Load balancer (Nginx)
- CI/CD pipeline (GitHub Actions)

## Testing Strategy

### Unit Tests
- Backend API endpoints
- LLM integration functions
- Speech service wrappers
- Database operations

### Integration Tests
- End-to-end user flows
- LLM evaluation accuracy
- Speech service integration
- Database transactions

### Performance Tests
- Load testing (concurrent users)
- LLM response time
- Speech processing latency
- Database query performance

## Future Enhancements

### Technical Improvements
- WebSocket for real-time interaction
- Progressive Web App (PWA)
- Mobile native apps (React Native)
- GraphQL API
- Microservices architecture
- Multi-language support
- Offline mode with local LLM

### Feature Additions
- Video response analysis
- Collaborative learning sessions
- Teacher dashboard and analytics
- Custom question creation
- Integration with educational platforms
- Gamification engine

---

**Document Version:** 1.0  
**Last Updated:** February 15, 2026  
**Status:** Draft  
**Related Documents:** requirements.md
