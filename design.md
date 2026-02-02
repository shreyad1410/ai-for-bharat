# Sahayak AI – Voice-First Civic Information Assistant for Bharat
## Design Document

### 1. High-Level Architecture

Sahayak AI follows a simplified, cloud-native architecture designed for rapid prototyping and demonstration of core voice-first civic assistance capabilities.

**Prototype Architecture Overview:**
```
User Interfaces → API Gateway → AI Processing Engine → Scheme Database
     ↓              ↓              ↓                    ↓
Voice/WhatsApp   Authentication   Natural Language    Government Data
Web Interface    & Rate Limiting  Processing          Repository
```

**Key Architectural Principles:**
- **Simplicity**: Minimal viable architecture for prototype demonstration
- **Accessibility**: Voice-first design with multi-channel support
- **Reliability**: Basic error handling and fallback mechanisms
- **Scalability**: Foundation that can grow beyond prototype phase

**Data Flow:**
1. User input (voice/text) → Speech/Text processing
2. Intent recognition → Simple eligibility assessment
3. Scheme matching → Plain-language response generation
4. Multi-channel output delivery

### 2. Major Components

**2.1 Frontend Layer**
- **Voice-First Mobile App**: Native mobile application optimized for voice interactions
- **Lightweight Web Interface**: Basic responsive design accessible on any device
- **WhatsApp Integration**: Bot integration supporting both chat and voice messages

**2.2 API Gateway & Basic Security**
- **Request Routing**: Simple routing based on channel (voice, web, WhatsApp)
- **Basic Authentication**: Simple session management
- **Rate Limiting**: Basic protection against abuse

**2.3 AI Processing Engine**
- **Speech Recognition**: Convert voice to text in target languages
- **Intent Understanding**: Recognize user queries and needs
- **Simple Eligibility Logic**: Basic matching against scheme criteria
- **Response Generation**: Create plain-language explanations
- **Text-to-Speech**: Convert responses back to voice

**2.4 Backend Services**
- **Conversation Handler**: Manage simple conversation flow
- **Scheme Information Service**: Store and retrieve government scheme data
- **Document Checklist Generator**: Create simple application guidance
- **Escalation Service**: Handle low-confidence scenarios with CSC referrals and helpline information

**2.5 Data Layer**
- **Scheme Database**: Core government scheme information
- **Session Storage**: Temporary conversation context
- **Basic Analytics**: Simple usage tracking

### 3. System & User Flows

**3.1 Primary User Journey: Simple Scheme Discovery**

**Step 1: Initial Contact**
- User opens voice-first mobile app, WhatsApp, or visits website
- System greets in detected language (Hindi, English, Bengali, Tamil)
- Simple welcome message

**Step 2: Basic Questions**
- AI asks 3-4 simple questions: "What is your age group?" "What work do you do?"
- Natural language processing interprets responses
- No complex profiling or data storage

**Step 3: Simple Eligibility Check**
- AI matches user responses against basic scheme criteria
- Provides simple guidance: "You might be eligible" or "You're unlikely to qualify"
- Explains reasoning in plain language

**Step 4: Plain-Language Explanation**
- Explains scheme in everyday terms
- Covers who it's for, key benefits, and common misconceptions
- Uses simple examples relevant to user's situation

**Step 5: Application Guidance & Escalation**
- Provides step-by-step application process
- Lists required documents in simple terms
- Explains where to apply (online portal or local office)
- Offers to send information to user's phone
- **When AI confidence is low**: Suggests visiting nearest Common Service Centre (CSC) or contacting local helpline
- Provides printable or shareable checklists to take along

**3.2 Alternative Flows**
- **Quick Information**: Direct answers to specific scheme questions
- **Error Handling**: Simple clarification when system doesn't understand
- **Multi-Language**: Seamless switching between supported languages
- **Escalation Flow**: Graceful handoff to human assistance when needed

### 4. AWS Integration Strategy

**Core AWS Services for Prototype:**

**Amazon Transcribe**
- **Purpose**: Speech-to-text conversion for voice interactions
- **Implementation**: Real-time streaming API for Hindi, English, Bengali, Tamil
- **Configuration**: Custom vocabulary for government terminology
- **Justification**: Essential for voice-first accessibility in local languages

**Amazon Polly**
- **Purpose**: Text-to-speech for audio responses
- **Implementation**: Neural voices optimized for Indian languages
- **Configuration**: Standard speech rate with option for slower delivery
- **Justification**: Enables audio responses for low-literacy users

**Amazon Bedrock**
- **Purpose**: Natural language understanding and response generation
- **Implementation**: Foundation models for intent recognition and plain-language explanations
- **Configuration**: Fine-tuned prompts for government scheme context
- **Justification**: Core AI capability for understanding user needs and generating appropriate responses

**AWS Lambda**
- **Purpose**: Serverless backend processing
- **Implementation**: Event-driven functions for API endpoints and business logic
- **Configuration**: Auto-scaling based on request volume
- **Justification**: Cost-effective, scalable compute for prototype with variable usage

**Amazon DynamoDB**
- **Purpose**: Data storage for schemes and session management
- **Implementation**: NoSQL database for scheme information and temporary conversation state
- **Configuration**: On-demand billing for prototype phase
- **Justification**: Fast, scalable storage suitable for structured scheme data

**Amazon API Gateway**
- **Purpose**: API management and routing
- **Implementation**: RESTful endpoints for web, WhatsApp, and voice channels
- **Configuration**: Basic throttling and authentication
- **Justification**: Unified entry point for multiple client interfaces

**Supporting Services:**

**Amazon Connect** (Voice Channel)
- Cloud-based contact center for toll-free number integration
- Basic call routing and recording capabilities

**Amazon S3** (Content Storage)
- Static content hosting and document storage
- Backup storage for scheme documents and audio files

### 5. Technical Implementation Logic

**5.1 Natural Language Processing Pipeline**

**Input Processing:**
```
Voice/Text Input → Language Detection → Speech-to-Text (if needed)
     ↓
Text Normalization → Intent Classification → Entity Extraction
     ↓
Context Understanding → Response Generation → Text-to-Speech (if needed)
```

**Language Support Strategy:**
- **Primary Languages**: Hindi, English (Phase 1 focus)
- **Secondary Languages**: Bengali, Tamil (Phase 1 expansion)
- **Implementation**: AWS Transcribe and Polly native support
- **Fallback**: English translation for unsupported languages

**5.2 Eligibility Assessment Logic**

**Simple Matching Algorithm:**
```
User Responses → Demographic Extraction → Scheme Criteria Matching
     ↓
Eligibility Scoring → Confidence Assessment → Plain-Language Response
```

**Decision Framework:**
- **High Match (>80%)**: "You might be eligible for this scheme"
- **Medium Match (50-80%)**: "This scheme could be relevant, but check with local office"
- **Low Match (<50%)**: "This scheme is unlikely to apply to your situation"

**5.3 Conversation Management**

**Session Handling:**
- Temporary storage of conversation context in DynamoDB
- Session timeout after 30 minutes of inactivity
- No persistent user data storage for privacy compliance

**Multi-Turn Dialogue:**
- Context preservation across questions and responses
- Simple state machine for conversation flow
- Graceful handling of topic changes and clarifications

**5.4 Multi-Channel Integration**

**Channel-Specific Adaptations:**
- **Voice-First Mobile App**: Native app with optimized voice recognition and speech synthesis
- **WhatsApp**: Text and voice message support with rich media capabilities
- **Web**: Lightweight interface accessible on any device with optional voice input

**Unified Backend Processing:**
- Common API layer handles all channels
- Channel-specific formatting in response layer
- Consistent business logic across all interfaces

**5.5 Escalation and Confidence Management**

**Confidence Assessment:**
- **High Confidence (>80%)**: Provide direct guidance and application steps
- **Medium Confidence (50-80%)**: Ask clarifying questions before proceeding
- **Low Confidence (<50%)**: Trigger escalation process

**Escalation Process:**
- Identify nearest Common Service Centre (CSC) based on user location
- Provide local helpline contact information
- Generate printable or shareable checklist for offline reference
- Maintain conversation context for potential follow-up

**5.6 Data Management Strategy**

**Scheme Information:**
- Static database of government schemes with basic metadata
- Manual updates during prototype phase
- Structured data format for easy querying and matching

**Privacy and Security:**
- No storage of personally identifiable information
- Session-based temporary data only
- Basic encryption for data in transit and at rest

**Analytics and Monitoring:**
- Simple usage metrics collection
- Basic error logging and performance monitoring
- Privacy-compliant interaction tracking for system improvement

This technical architecture provides a solid foundation for the Sahayak AI prototype while maintaining simplicity and focus on core functionality demonstration.

This technical architecture ensures Sahayak AI can serve millions of users while maintaining high performance, security, and accessibility standards across India's diverse digital landscape.