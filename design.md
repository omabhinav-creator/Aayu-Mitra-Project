# Design Document: Aayu-Mitra Elderly Care Companion

## Overview

Aayu-Mitra is a voice-first mobile application designed for India's elderly population, particularly those who are illiterate or non-tech-savvy. The system leverages AWS cloud services to provide medicine identification, generic alternative discovery, medication adherence, and safety monitoring through vernacular voice interfaces.

The application addresses two critical problems: medication safety (preventing confusion due to poor eyesight and English labels) and affordability (discovering cheaper Jan Aushadhi generic alternatives). The design prioritizes accessibility, reliability, and cultural sensitivity for the target demographic.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile App Layer"
        UI[Flutter Mobile App]
        Voice[Voice Interface]
        Camera[Camera Module]
        Storage[Local Storage]
    end
    
    subgraph "AWS Cloud Services"
        API[API Gateway]
        Lambda[Lambda Functions]
        S3[S3 Storage]
        Textract[AWS Textract]
        Polly[AWS Polly TTS]
        Rekognition[AWS Rekognition]
    end
    
    subgraph "Data Layer"
        RDS[(RDS Database)]
        JanDB[(Jan Aushadhi DB)]
        DrugDB[(Drug Interaction DB)]
    end
    
    subgraph "External Services"
        WhatsApp[WhatsApp Business API]
        Maps[Google Maps API]
    end
    
    UI --> API
    Voice --> UI
    Camera --> UI
    UI --> Storage
    
    API --> Lambda
    Lambda --> S3
    Lambda --> Textract
    Lambda --> Polly
    Lambda --> Rekognition
    Lambda --> RDS
    Lambda --> JanDB
    Lambda --> DrugDB
    Lambda --> WhatsApp
    Lambda --> Maps
```

### System Components

**Mobile Application (Flutter)**
- Cross-platform compatibility (Android/iOS)
- Voice-first interface with large, high-contrast UI elements
- Offline capability for critical functions
- Camera integration for medicine scanning
- Local storage for user preferences and cached data

**Cloud Processing Layer (AWS)**
- API Gateway for secure REST endpoints
- Lambda functions for serverless processing
- S3 for temporary image storage and static assets
- CloudWatch for monitoring and logging

**AI/ML Services**
- AWS Textract for OCR on medicine strips and prescriptions
- AWS Polly for text-to-speech in Hindi and Telugu
- AWS Rekognition for loose pill image comparison
- Custom ML models for medicine identification enhancement

## Components and Interfaces

### 1. Voice Interface Module

**Purpose**: Provides multilingual voice interaction capabilities

**Key Components**:
- Speech-to-Text (STT) using device native capabilities
- Text-to-Speech (TTS) using AWS Polly
- Language detection and switching
- Voice command processing

**Interfaces**:
```typescript
interface VoiceInterface {
  speak(text: string, language: Language): Promise<void>
  listen(): Promise<string>
  setLanguage(language: Language): void
  isListening(): boolean
}

enum Language {
  HINDI = 'hi-IN',
  TELUGU = 'te-IN',
  ENGLISH = 'en-IN'
}
```

### 2. Medicine Identification Service

**Purpose**: Processes medicine strip images to extract drug information

**Key Components**:
- Image preprocessing and quality validation
- OCR text extraction using AWS Textract
- Medicine name and dosage parsing
- Confidence scoring and validation

**Interfaces**:
```typescript
interface MedicineIdentificationService {
  identifyMedicine(image: ImageData): Promise<MedicineInfo>
  validateImageQuality(image: ImageData): Promise<QualityScore>
  extractDosageInfo(text: string): DosageSchedule
}

interface MedicineInfo {
  saltName: string
  brandName: string
  dosage: string
  manufacturer: string
  confidence: number
}
```

### 3. Jan Aushadhi Discovery Service

**Purpose**: Finds generic alternatives and provides cost comparisons

**Key Components**:
- Jan Aushadhi database integration
- Price comparison algorithms
- Store locator integration
- Savings calculation

**Interfaces**:
```typescript
interface JanAushadhiService {
  findGenericAlternative(saltName: string): Promise<GenericAlternative[]>
  calculateSavings(brandedPrice: number, genericPrice: number): number
  findNearestStores(location: Coordinates): Promise<Store[]>
}

interface GenericAlternative {
  productName: string
  price: number
  availability: boolean
  nearestStore: Store
  potentialSavings: number
}
```

### 4. Medication Adherence System

**Purpose**: Manages medication schedules and reminders

**Key Components**:
- Schedule parsing from prescriptions
- Reminder notification system
- Adherence tracking
- Escalation protocols

**Interfaces**:
```typescript
interface AdherenceSystem {
  createSchedule(prescription: PrescriptionData): Promise<MedicationSchedule>
  setReminder(schedule: MedicationSchedule): Promise<void>
  trackAdherence(medicationId: string, taken: boolean): Promise<void>
  triggerEscalation(userId: string, medicationId: string): Promise<void>
}

interface MedicationSchedule {
  medicationId: string
  dosageTimes: Time[]
  frequency: string
  duration: number
  instructions: string
}
```

### 5. Safety Alert System

**Purpose**: Implements multi-tier notification and escalation protocols

**Key Components**:
- Notification queue management
- WhatsApp integration for caregiver alerts
- Silent mode override capabilities
- Alert acknowledgment tracking

**Interfaces**:
```typescript
interface SafetyAlertSystem {
  sendUserAlert(alert: Alert): Promise<void>
  escalateToCaregiver(userId: string, alert: Alert): Promise<void>
  overrideSilentMode(): Promise<void>
  trackAlertResponse(alertId: string, response: AlertResponse): Promise<void>
}

interface Alert {
  id: string
  type: AlertType
  severity: AlertSeverity
  message: string
  timestamp: Date
}
```

## Data Models

### User Profile
```typescript
interface UserProfile {
  id: string
  age: number
  gender: Gender
  preferredLanguage: Language
  primaryCaregiver: Contact
  secondaryCaregiver: Contact
  medicalConditions: string[]
  createdAt: Date
  updatedAt: Date
}

interface Contact {
  name: string
  phoneNumber: string
  whatsappEnabled: boolean
  relationship: string
}
```

### Medicine Record
```typescript
interface MedicineRecord {
  id: string
  userId: string
  saltName: string
  brandName: string
  dosage: string
  imageUrl: string
  identificationDate: Date
  confidence: number
  genericAlternative?: GenericAlternative
  schedule?: MedicationSchedule
}
```

### Adherence Log
```typescript
interface AdherenceLog {
  id: string
  userId: string
  medicationId: string
  scheduledTime: Date
  actualTime?: Date
  status: AdherenceStatus
  alertsSent: Alert[]
  caregiverNotified: boolean
}

enum AdherenceStatus {
  TAKEN = 'taken',
  MISSED = 'missed',
  DELAYED = 'delayed',
  PENDING = 'pending'
}
```

### Jan Aushadhi Database Schema
```typescript
interface JanAushadhiProduct {
  productCode: string
  productName: string
  saltName: string
  strength: string
  dosageForm: string
  packSize: string
  mrp: number
  therapeuticGroup: string
  manufacturer: string
  availability: boolean
}

interface JanAushadhiStore {
  storeId: string
  storeName: string
  address: string
  coordinates: Coordinates
  phoneNumber: string
  operatingHours: string
  productsAvailable: string[]
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, I've identified the following testable properties after eliminating redundancy:

**Property 1: OCR Text Extraction Performance**
*For any* medicine strip or prescription image with sufficient quality, OCR processing should complete within 5 seconds and extract readable text containing medicine information.
**Validates: Requirements 1.1, 1.2, 3.1**

**Property 2: Medicine Information Parsing**
*For any* OCR-extracted text containing medicine information, the system should correctly identify salt names and dosage information with appropriate confidence scores.
**Validates: Requirements 1.2**

**Property 3: Multilingual Voice Output Consistency**
*For any* identified medicine information or system message, TTS output should be generated in the user's selected language and be audibly clear.
**Validates: Requirements 1.3, 2.2, 7.2**

**Property 4: Image Quality Validation**
*For any* uploaded image with insufficient quality for OCR processing, the system should detect the quality issue and prompt for image retake with voice guidance.
**Validates: Requirements 1.4, 3.5**

**Property 5: Jan Aushadhi Database Query Completeness**
*For any* identified salt name, the system should query the Jan Aushadhi database and return either generic alternatives (if available) or inform the user that no alternatives exist.
**Validates: Requirements 2.1, 2.4, 2.5**

**Property 6: Generic Alternative Information Delivery**
*For any* salt name with available generic alternatives, the system should provide voice information about cost savings and directions to the nearest Jan Aushadhi store.
**Validates: Requirements 2.2, 2.3**

**Property 7: Medication Schedule Creation**
*For any* valid dosage code or user-provided timing information, the system should create appropriate medication reminder schedules with correct timing intervals.
**Validates: Requirements 3.2, 4.3**

**Property 8: Multi-Medicine Schedule Management**
*For any* prescription containing multiple medicines, the system should create separate, non-conflicting reminder schedules for each medication.
**Validates: Requirements 3.3**

**Property 9: Speech Recognition Error Handling**
*For any* unclear or failed speech input, the system should request clarification up to 3 times before offering alternative input methods.
**Validates: Requirements 4.4, 4.5**

**Property 10: Alert Escalation Protocol**
*For any* missed medication reminder, the system should follow the complete escalation sequence: user notification → second notification (15 min) → primary caregiver alert → secondary caregiver alert (30 min).
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

**Property 11: Alert Cancellation and Logging**
*For any* medication taken after reminder, the system should immediately cancel all pending alerts and log the adherence event with timestamp.
**Validates: Requirements 5.5**

**Property 12: Loose Pill Image Comparison**
*For any* loose pill image, the system should compare it against all previously stored medicine strips and provide appropriate match/no-match feedback with confidence levels.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

**Property 13: Language Selection and Consistency**
*For any* selected language preference, all subsequent voice interactions should consistently use that language until explicitly changed by the user.
**Validates: Requirements 7.2, 7.5**

**Property 14: TTS Fallback Mechanism**
*For any* TTS service unavailability, the system should seamlessly switch to pre-recorded audio files without interrupting user interaction flow.
**Validates: Requirements 7.4**

**Property 15: Offline Data Access**
*For any* medicine identification request during offline mode, the system should use cached data when available or inform the user about connectivity requirements.
**Validates: Requirements 8.1, 8.5**

**Property 16: Data Synchronization**
*For any* data created during offline mode, the system should automatically sync with cloud services when connectivity is restored.
**Validates: Requirements 8.3, 8.4**

**Property 17: Contact Setup Workflow**
*For any* emergency contact information entered, the system should verify phone numbers via voice readback, test WhatsApp connectivity, and confirm activation.
**Validates: Requirements 9.2, 9.3, 9.4, 9.5**

**Property 18: Profile Setup Workflow**
*For any* user profile information entered, the system should confirm details via voice readback, store securely, and proceed to contact setup.
**Validates: Requirements 10.2, 10.3, 10.4**

**Property 19: Data Security and Encryption**
*For any* sensitive user data, the system should encrypt transmissions using TLS 1.3, encrypt storage at rest, and maintain audit logs for all access.
**Validates: Requirements 11.1, 11.2, 11.5**

**Property 20: Data Cleanup and Privacy**
*For any* processed images or deletion requests, the system should remove data within specified timeframes (immediate for images, 24 hours for deletion requests).
**Validates: Requirements 11.3, 11.4**

## Error Handling

### Image Processing Errors
- **Poor Image Quality**: Voice guidance for retaking photos with better lighting and focus
- **OCR Failures**: Fallback to manual voice input for critical information
- **Network Timeouts**: Retry mechanisms with exponential backoff for cloud services

### Voice Interface Errors
- **Speech Recognition Failures**: Progressive clarification requests (up to 3 attempts)
- **TTS Service Unavailability**: Automatic fallback to pre-recorded audio files
- **Language Detection Issues**: Default to user's preferred language with manual override option

### Database and Connectivity Errors
- **Jan Aushadhi Database Unavailable**: Graceful degradation with retry suggestions
- **WhatsApp API Failures**: SMS fallback for critical caregiver notifications
- **Offline Mode**: Local caching with sync queue for when connectivity returns

### Medication Safety Errors
- **Pill Identification Failures**: Conservative approach - advise consulting original packaging
- **Low Confidence Matches**: Always err on the side of caution with clear warnings
- **Missing Caregiver Contacts**: Prevent app usage until emergency contacts are configured

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of medicine identification with known inputs/outputs
- Edge cases like empty images, corrupted data, or network failures
- Integration points between AWS services and mobile app
- Error conditions and fallback mechanisms
- Specific user interface interactions and workflows

**Property-Based Tests** focus on:
- Universal properties that must hold across all possible inputs
- Comprehensive input coverage through randomization
- Validation of the 20 correctness properties defined above
- Each property test configured to run minimum 100 iterations
- Randomized generation of medicine images, user inputs, and system states

### Property Test Configuration

**Testing Framework**: Use Hypothesis (Python) for backend services and fast-check (TypeScript) for mobile app components.

**Test Execution**:
- Minimum 100 iterations per property test due to randomization
- Each property test tagged with format: **Feature: aayu-mitra-elderly-care, Property {number}: {property_text}**
- Property tests reference their corresponding design document property
- Automated execution in CI/CD pipeline with failure reporting

**Test Data Generation**:
- Synthetic medicine strip images with various quality levels
- Random salt names and dosage codes from pharmaceutical databases
- Simulated user profiles with different age groups and languages
- Mock prescription documents with various formats and clarity levels

### Integration Testing

**AWS Service Integration**:
- End-to-end testing with actual AWS Textract, Polly, and Rekognition services
- Mock services for development and unit testing environments
- Performance testing for 5-second OCR requirement
- Cost optimization testing to minimize AWS service usage

**WhatsApp Business API Testing**:
- Sandbox environment for caregiver notification testing
- Message delivery confirmation and retry mechanisms
- Rate limiting and quota management testing

**Offline Capability Testing**:
- Network disconnection simulation during various app states
- Cache invalidation and data consistency testing
- Sync conflict resolution when connectivity returns

### Accessibility Testing

**Voice Interface Testing**:
- Audio quality validation across different device speakers
- Background noise interference testing
- Speech recognition accuracy with elderly speech patterns
- Multi-language TTS quality assessment

**Visual Interface Testing**:
- High contrast mode compatibility
- Large font size support
- Touch target size validation for elderly users
- Screen reader compatibility testing

### Security Testing

**Data Protection**:
- Encryption validation for data in transit and at rest
- Penetration testing for API endpoints
- Privacy compliance testing (data deletion, access logging)
- Secure storage validation on mobile devices

**Authentication and Authorization**:
- Caregiver contact verification testing
- WhatsApp API security token management
- AWS service authentication and role-based access testing