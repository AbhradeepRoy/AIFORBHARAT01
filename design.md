# Design Document: NyayAI Legal Assistant

## Overview

NyayAI is a comprehensive AI-powered legal and civic assistant designed to democratize access to legal information and processes in India. The system combines Retrieval-Augmented Generation (RAG) with multilingual natural language processing to provide accurate, accessible legal guidance through multiple platforms including WhatsApp, web, and mobile applications.

The architecture emphasizes preventing AI hallucination through verified legal sources, supporting multiple Indian languages with speech capabilities, and generating ready-to-submit legal documents. The system serves as a bridge between complex legal processes and common citizens who lack legal literacy or resources.

## Architecture

The system follows a microservices architecture with clear separation of concerns:

```mermaid
graph TB
    subgraph "Client Layer"
        WA[WhatsApp Bot]
        WEB[Web Application]
        MOB[Mobile App]
    end
    
    subgraph "API Gateway"
        GW[FastAPI Gateway]
    end
    
    subgraph "Core Services"
        LKE[Legal Knowledge Engine]
        LP[Language Processor]
        DT[Decision Tree Service]
        DG[Document Generator]
        US[User Session Service]
    end
    
    subgraph "AI/ML Layer"
        RAG[RAG System]
        NLP[Multilingual NLP]
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
        LLM[Language Model]
    end
    
    subgraph "Data Layer"
        VDB[Vector Database]
        KDB[Knowledge Database]
        UDB[User Database]
        CACHE[Redis Cache]
    end
    
    WA --> GW
    WEB --> GW
    MOB --> GW
    
    GW --> LKE
    GW --> LP
    GW --> DT
    GW --> DG
    GW --> US
    
    LKE --> RAG
    LP --> NLP
    LP --> STT
    LP --> TTS
    DT --> LLM
    DG --> LLM
    
    RAG --> VDB
    RAG --> KDB
    US --> UDB
    LKE --> CACHE
```

## Components and Interfaces

### 1. Legal Knowledge Engine (LKE)

**Purpose**: Provides accurate legal information using RAG to prevent hallucination.

**Key Components**:
- **Vector Store**: FAISS-based vector database containing embeddings of legal documents
- **Knowledge Base**: Curated legal content including IPC/BNS sections, Consumer Protection Act, cyber laws
- **Retrieval System**: Semantic search for relevant legal information
- **Source Verification**: Ensures all responses cite verified legal sources

**Interface**:
```python
class LegalKnowledgeEngine:
    def query_legal_info(self, query: str, language: str) -> LegalResponse
    def get_relevant_sections(self, case_type: str) -> List[LegalSection]
    def verify_legal_claim(self, claim: str) -> VerificationResult
```

### 2. Language Processor (LP)

**Purpose**: Handles multilingual communication including speech processing.

**Key Components**:
- **Language Detection**: Automatic detection of user's language
- **Speech-to-Text**: Converts voice input to text using Google Speech API
- **Text-to-Speech**: Converts responses to speech for accessibility
- **Translation Engine**: Translates between languages while preserving legal terminology
- **Simplification Module**: Converts complex legal language to common terms

**Interface**:
```python
class LanguageProcessor:
    def detect_language(self, text: str) -> str
    def speech_to_text(self, audio: bytes, language: str) -> str
    def text_to_speech(self, text: str, language: str) -> bytes
    def simplify_legal_text(self, text: str, language: str) -> str
```

### 3. Decision Tree Service (DT)

**Purpose**: Guides users through contextual questioning to determine appropriate legal action.

**Key Components**:
- **Question Engine**: Generates contextual follow-up questions
- **Case Classifier**: Categorizes issues as civil, criminal, cyber, or consumer-related
- **Context Manager**: Maintains conversation state and user responses
- **Recommendation Engine**: Suggests appropriate legal actions and authorities

**Interface**:
```python
class DecisionTreeService:
    def start_consultation(self, initial_query: str) -> ConsultationSession
    def ask_follow_up(self, session_id: str, response: str) -> NextQuestion
    def classify_case(self, session_id: str) -> CaseClassification
    def get_recommendations(self, session_id: str) -> List[Recommendation]
```

### 4. Document Generator (DG)

**Purpose**: Creates ready-to-submit legal documents based on user information.

**Key Components**:
- **Template Engine**: Manages legal document templates
- **Field Mapper**: Maps user responses to document fields
- **Format Converter**: Generates documents in multiple languages
- **Validation System**: Ensures document completeness and accuracy

**Interface**:
```python
class DocumentGenerator:
    def generate_fir_draft(self, case_details: CaseDetails) -> Document
    def generate_consumer_complaint(self, complaint_details: ComplaintDetails) -> Document
    def generate_rti_application(self, rti_details: RTIDetails) -> Document
    def validate_document(self, document: Document) -> ValidationResult
```

### 5. User Session Service (US)

**Purpose**: Manages user sessions and data across platforms.

**Key Components**:
- **Session Manager**: Maintains conversation context
- **User Profile**: Stores user preferences and history
- **Platform Adapter**: Handles different platform-specific requirements
- **Privacy Manager**: Ensures data protection and compliance

**Interface**:
```python
class UserSessionService:
    def create_session(self, platform: str, user_id: str) -> Session
    def update_session(self, session_id: str, data: dict) -> None
    def get_session_context(self, session_id: str) -> SessionContext
    def cleanup_session(self, session_id: str) -> None
```

## Data Models

### Core Data Structures

```python
@dataclass
class LegalResponse:
    content: str
    sources: List[LegalSource]
    confidence: float
    language: str
    simplified_version: Optional[str]

@dataclass
class LegalSource:
    section: str
    act_name: str
    url: str
    relevance_score: float

@dataclass
class CaseDetails:
    case_type: str  # civil, criminal, cyber, consumer
    description: str
    parties_involved: List[str]
    evidence: List[Evidence]
    timeline: List[TimelineEvent]
    user_language: str

@dataclass
class Document:
    template_type: str
    content: str
    language: str
    required_fields: List[str]
    generated_at: datetime
    validation_status: str

@dataclass
class ConsultationSession:
    session_id: str
    user_id: str
    platform: str
    current_question: str
    responses: Dict[str, str]
    case_classification: Optional[str]
    recommendations: List[str]
    created_at: datetime
```

### Database Schema

**Knowledge Database (PostgreSQL)**:
- `legal_sections`: Legal provisions with metadata
- `government_schemes`: Welfare program information
- `document_templates`: Legal document templates
- `authorities`: Contact information for legal authorities

**Vector Database (FAISS)**:
- Legal document embeddings for semantic search
- Government scheme embeddings
- FAQ embeddings for common queries

**User Database (PostgreSQL)**:
- `users`: User profiles and preferences
- `sessions`: Active consultation sessions
- `documents`: Generated document history
- `feedback`: User feedback and ratings

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, the following properties ensure system correctness:

### Property 1: Language Consistency
*For any* user input in a supported Indian language, the system should detect the language correctly and respond in the same language, with text-to-speech capability available for all responses.
**Validates: Requirements 1.1, 1.2, 1.4**

### Property 2: Source Grounding
*For any* legal information response, all factual claims should be traceable to verified sources in the curated legal database, with proper citations included.
**Validates: Requirements 2.1, 2.3, 2.4**

### Property 3: Government Scheme Information Completeness
*For any* government scheme query, the response should include relevant program information, eligibility criteria, application procedures, required documents, and official portal links.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 4: Decision Tree Guidance
*For any* user problem description, the system should generate contextual follow-up questions, classify the issue correctly, and provide specific guidance with document requirements and authority information.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 5: Document Generation Completeness
*For any* completed consultation session, the system should generate appropriate legal documents in both the user's language and English, including all provided case details and following official legal formatting standards.
**Validates: Requirements 5.1, 5.3, 5.4, 5.5**

### Property 6: Multi-Platform Input Handling
*For any* input type (text, voice, image) on WhatsApp, the system should process it appropriately and maintain consistent functionality across platforms.
**Validates: Requirements 6.2**

### Property 7: Cross-Platform Data Consistency
*For any* user session, conversation context and user data should remain consistent and synchronized across different platform interfaces.
**Validates: Requirements 6.3, 6.5**

### Property 8: Offline Query Support
*For any* common legal query, the system should provide cached information when internet connectivity is limited.
**Validates: Requirements 6.4**

### Property 9: Cybercrime Handling Completeness
*For any* cybercrime report, the system should collect all required details (amount, platform, timeline), classify the cybercrime type, explain user rights, generate complaint drafts with technical details, and provide portal links.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 10: Data Security and Privacy
*For any* user communication or stored data, the system should apply encryption and allow document review before finalization, with sensitive data deleted according to retention policies.
**Validates: Requirements 8.1, 8.3, 8.4**

## Error Handling

The system implements comprehensive error handling across all components:

### 1. Language Processing Errors
- **Speech Recognition Failures**: Fallback to text input with user notification
- **Language Detection Errors**: Default to Hindi with option for user to specify language
- **Translation Errors**: Provide original text with error notification

### 2. Legal Knowledge Engine Errors
- **No Relevant Information Found**: Suggest alternative queries and provide general guidance
- **Source Verification Failures**: Clearly indicate uncertainty and suggest consulting legal professionals
- **Database Connection Issues**: Use cached responses for common queries

### 3. Document Generation Errors
- **Incomplete Information**: Highlight missing fields and request additional details
- **Template Errors**: Provide basic document structure with manual completion instructions
- **Format Validation Failures**: Show specific formatting issues and correction suggestions

### 4. Platform-Specific Errors
- **WhatsApp API Failures**: Queue messages for retry and notify users of delays
- **Network Connectivity Issues**: Switch to offline mode with cached content
- **Session Timeout**: Gracefully save progress and allow session restoration

### 5. Security and Privacy Errors
- **Encryption Failures**: Reject request and log security incident
- **Data Retention Violations**: Automatic data purging with audit logging
- **Privacy Policy Access Issues**: Provide alternative access methods

## Testing Strategy

The testing approach combines unit testing for specific scenarios with property-based testing for comprehensive coverage:

### Unit Testing
- **Component Integration**: Test interactions between services
- **Platform-Specific Functionality**: Verify WhatsApp, web, and mobile interfaces
- **Error Scenarios**: Test all error handling paths
- **Edge Cases**: Test boundary conditions and unusual inputs
- **Security Features**: Verify encryption and data protection

### Property-Based Testing
- **Framework**: Use Hypothesis (Python) for property-based testing
- **Test Configuration**: Minimum 100 iterations per property test
- **Coverage**: Each correctness property implemented as a separate test
- **Data Generation**: Smart generators for legal queries, user profiles, and document templates

**Property Test Examples**:
```python
# Feature: nyayai-legal-assistant, Property 1: Language Consistency
@given(text_in_supported_language())
def test_language_consistency(user_input):
    detected_lang = system.detect_language(user_input.text)
    response = system.process_query(user_input.text)
    assert response.language == detected_lang
    assert system.has_tts_capability(response)

# Feature: nyayai-legal-assistant, Property 2: Source Grounding  
@given(legal_query())
def test_source_grounding(query):
    response = system.get_legal_information(query)
    for claim in response.factual_claims:
        assert system.verify_source_exists(claim.source)
        assert claim.source in system.knowledge_base
```

### Integration Testing
- **End-to-End Workflows**: Complete user journeys from query to document generation
- **Cross-Platform Consistency**: Verify identical functionality across platforms
- **Performance Testing**: Response times and system load handling
- **Security Testing**: Penetration testing and vulnerability assessment

### Acceptance Testing
- **User Scenario Testing**: Real-world legal scenarios with domain experts
- **Accessibility Testing**: Screen readers and assistive technology compatibility
- **Multilingual Testing**: Native speakers validate language accuracy
- **Legal Accuracy Review**: Legal professionals verify document templates and guidance

<function_calls>
<invoke name="prework">
<parameter name="featureName">nyayai-legal-assistant