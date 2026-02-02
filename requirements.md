# Requirements Document

## Introduction

Aayu-Mitra is an AI-powered elderly care companion mobile application designed specifically for India's illiterate and non-tech-savvy elderly population. The system addresses critical safety and affordability challenges by providing visual medicine identification, generic medicine alternatives, medication adherence support, and multi-tier safety protocols through voice-based interactions in vernacular languages.

## Glossary

- **System**: The Aayu-Mitra mobile application and its cloud services
- **User**: Elderly person using the application
- **Primary_Caregiver**: First emergency contact for the elderly user
- **Secondary_Caregiver**: Second emergency contact for escalation
- **Medicine_Strip**: Packaged medicine with foil containing printed information
- **Salt_Name**: Active pharmaceutical ingredient name
- **Jan_Aushadhi**: Government generic medicine program (PMBJP)
- **Dosage_Code**: Medicine timing notation (e.g., "1-0-1" means morning-afternoon-night)
- **OCR_Service**: AWS Textract optical character recognition
- **TTS_Service**: AWS Polly text-to-speech service
- **Loose_Pill**: Individual medicine tablet without packaging

## Requirements

### Requirement 1: Visual Medicine Identification

**User Story:** As an elderly user with poor eyesight, I want to take a photo of my medicine strip and hear what medicine it is in my local language, so that I can identify my medicines correctly without reading English labels.

#### Acceptance Criteria

1. WHEN a user captures a photo of a medicine strip, THE System SHALL extract text using OCR_Service within 5 seconds
2. WHEN text extraction is complete, THE System SHALL identify the Salt_Name and dosage information from the extracted text
3. WHEN Salt_Name is identified, THE System SHALL convert the information to vernacular audio using TTS_Service in the user's preferred language
4. WHEN the photo quality is insufficient for OCR, THE System SHALL prompt the user to retake the photo with voice guidance
5. WHEN no medicine information is detected, THE System SHALL inform the user via voice that no medicine was found

### Requirement 2: Jan Aushadhi Generic Alternative Discovery

**User Story:** As an elderly user concerned about medicine costs, I want to know if my branded medicine has a cheaper generic alternative available at Jan Aushadhi stores, so that I can save money on my medications.

#### Acceptance Criteria

1. WHEN a medicine is identified, THE System SHALL check the Jan_Aushadhi database for generic alternatives with the same Salt_Name
2. WHEN a generic alternative exists, THE System SHALL inform the user via voice about the availability and potential cost savings
3. WHEN a generic alternative is found, THE System SHALL provide directions to the nearest Jan_Aushadhi store
4. WHEN no generic alternative exists, THE System SHALL inform the user that no cheaper alternative is available
5. WHEN the Jan_Aushadhi database is unavailable, THE System SHALL inform the user to try again later

### Requirement 3: Prescription-Based Medication Scheduling

**User Story:** As an elderly user with a prescription, I want the system to automatically set up my medicine reminders by scanning my prescription, so that I don't have to manually configure complex schedules.

#### Acceptance Criteria

1. WHEN a user scans a prescription document, THE System SHALL extract Dosage_Code information using OCR_Service
2. WHEN Dosage_Code is extracted, THE System SHALL automatically create medication reminders based on the schedule
3. WHEN multiple medicines are prescribed, THE System SHALL create separate reminder schedules for each medicine
4. WHEN Dosage_Code extraction fails, THE System SHALL ask the user verbally to provide timing information
5. WHEN prescription scan is unclear, THE System SHALL prompt the user to retake the photo

### Requirement 4: Voice-Based Manual Scheduling

**User Story:** As an elderly user without a prescription, I want to set up medicine reminders by speaking to the app, so that I can schedule my medications without needing to read or type.

#### Acceptance Criteria

1. WHEN a user chooses manual scheduling, THE System SHALL ask for medicine timing using voice prompts in vernacular language
2. WHEN the user responds with timing information, THE System SHALL confirm the schedule by repeating it back
3. WHEN the user confirms the schedule, THE System SHALL create the medication reminders
4. WHEN the user's speech is unclear, THE System SHALL ask for clarification up to 3 times
5. WHEN speech recognition fails repeatedly, THE System SHALL offer alternative input methods

### Requirement 5: Multi-Tier Safety Alert System

**User Story:** As a family member caring for an elderly person, I want to be notified if they miss their medication, so that I can ensure their safety and medication adherence.

#### Acceptance Criteria

1. WHEN a medication reminder time arrives, THE System SHALL notify the user with voice alert and override silent mode
2. WHEN the user doesn't respond within 15 minutes, THE System SHALL send a second notification
3. WHEN the user doesn't respond to the second notification within 15 minutes, THE System SHALL send WhatsApp alert to Primary_Caregiver
4. WHEN Primary_Caregiver doesn't acknowledge within 30 minutes, THE System SHALL escalate to Secondary_Caregiver
5. WHEN the user takes the medication, THE System SHALL cancel all pending alerts and log the adherence

### Requirement 6: Loose Pill Verification

**User Story:** As an elderly user who sometimes has loose pills, I want to verify that a loose pill matches my prescribed medicine, so that I can avoid taking the wrong medication.

#### Acceptance Criteria

1. WHEN a user scans a loose pill, THE System SHALL compare it against previously scanned medicine strips using image recognition
2. WHEN the loose pill matches a known medicine, THE System SHALL confirm the match via voice
3. WHEN the loose pill doesn't match any known medicine, THE System SHALL warn the user not to take it
4. WHEN image recognition confidence is low, THE System SHALL advise the user to consult their medicine strip or caregiver
5. WHEN no previous medicine strips are stored, THE System SHALL inform the user to scan the original strip first

### Requirement 7: Multilingual Voice Interface

**User Story:** As an elderly user who speaks Telugu or Hindi, I want to interact with the app in my native language, so that I can understand and use the system effectively.

#### Acceptance Criteria

1. WHEN the app starts for the first time, THE System SHALL ask the user to select their preferred language
2. WHEN a language is selected, THE System SHALL use TTS_Service to provide all voice output in that language
3. WHEN the user wants to change language, THE System SHALL provide a voice-guided language selection menu
4. WHEN TTS_Service is unavailable, THE System SHALL use pre-recorded audio files as fallback
5. WHEN speech recognition is used, THE System SHALL process input in the user's selected language

### Requirement 8: Offline Capability for Critical Functions

**User Story:** As an elderly user in areas with poor internet connectivity, I want basic medicine identification to work offline, so that I can identify my medicines even without internet access.

#### Acceptance Criteria

1. WHEN internet connectivity is unavailable, THE System SHALL use cached medicine data for basic identification
2. WHEN offline mode is active, THE System SHALL inform the user about limited functionality
3. WHEN connectivity is restored, THE System SHALL sync any pending data with cloud services
4. WHEN critical alerts need to be sent offline, THE System SHALL queue them for delivery when connectivity returns
5. WHEN offline cache is empty, THE System SHALL inform the user that internet connection is required

### Requirement 9: Emergency Contact Management

**User Story:** As an elderly user, I want to easily set up my emergency contacts using simple text input, so that my family can be notified if I need help with my medications.

#### Acceptance Criteria

1. WHEN setting up emergency contacts, THE System SHALL provide text input fields for Primary_Caregiver name and phone number
2. WHEN Primary_Caregiver is set, THE System SHALL provide text input fields for Secondary_Caregiver information
3. WHEN contact information is entered, THE System SHALL verify the phone numbers by reading them back via voice
4. WHEN verification is confirmed, THE System SHALL test WhatsApp connectivity to both contacts
5. WHEN contact setup is complete, THE System SHALL inform the user via voice that emergency notifications are active

### Requirement 10: User Profile Setup

**User Story:** As an elderly user starting to use the app, I want to provide my basic information like age and gender using simple text input, so that the system can provide personalized care recommendations.

#### Acceptance Criteria

1. WHEN the app is first launched, THE System SHALL provide text input fields for age and gender selection
2. WHEN profile information is entered, THE System SHALL confirm the details by reading them back via voice
3. WHEN the user confirms their profile via voice or touch, THE System SHALL store the information securely
4. WHEN profile setup is complete, THE System SHALL proceed to emergency contact setup
5. WHEN text input is difficult for the user, THE System SHALL offer voice input as an alternative option

### Requirement 11: Data Privacy and Security

**User Story:** As an elderly user sharing sensitive health information, I want my medical data to be secure and private, so that my personal health information is protected.

#### Acceptance Criteria

1. WHEN medical data is transmitted, THE System SHALL encrypt all communications using TLS 1.3
2. WHEN storing user data, THE System SHALL encrypt sensitive information at rest
3. WHEN processing images, THE System SHALL delete uploaded photos after processing is complete
4. WHEN user requests data deletion, THE System SHALL remove all personal data within 24 hours
5. WHEN accessing user data, THE System SHALL log all access attempts for security auditing