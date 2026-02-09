# Design Document: SOS Emergency Detection Mobile App

## Overview

The SOS Emergency Detection Mobile App is a cross-platform mobile application that provides continuous, AI-powered emergency detection through offline voice recognition. The system architecture prioritizes reliability, privacy, and battery efficiency while maintaining high accuracy in emergency detection.

### Key Design Principles

1. **Offline-First Architecture**: All core functionality operates without internet connectivity, with cloud features as optional enhancements
2. **Privacy by Design**: Voice processing occurs entirely on-device with no cloud transmission of audio data
3. **Battery Efficiency**: Adaptive monitoring strategies balance protection with power consumption
4. **Fail-Safe Operation**: Multiple redundancy layers ensure emergency detection even under adverse conditions
5. **Cross-Platform Consistency**: Shared business logic with platform-specific optimizations

### Technology Stack

**Cross-Platform Framework**: React Native or Flutter for shared codebase across iOS and Android

**Offline Voice Recognition**:
- iOS: Apple's Speech Framework with on-device recognition
- Android: TensorFlow Lite with custom-trained keyword spotting models
- Fallback: Vosk offline speech recognition library for both platforms

**AI/ML Framework**:
- TensorFlow Lite for on-device inference
- Custom neural network for emergency phrase classification
- Context analysis using lightweight NLP models

**Location Services**:
- iOS: Core Location Framework
- Android: Google Location Services with fallback to GPS provider
- Offline map tile caching for location context

**Notification System**:
- Platform push notifications (APNs for iOS, FCM for Android)
- SMS via platform telephony APIs
- Direct phone calls via platform call APIs

**Data Storage**:
- SQLite for structured data (contacts, settings, logs)
- Encrypted file storage for audio clips
- Platform keychain/keystore for sensitive credentials

**Background Processing**:
- iOS: Background Modes (audio, location)
- Android: Foreground Service with notification
- WorkManager for scheduled tasks

## Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Mobile Application                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐      ┌──────────────┐    ┌─────────────┐ │
│  │   UI Layer   │      │  Background  │    │   Settings  │ │
│  │              │◄────►│   Service    │◄──►│   Manager   │ │
│  │  - Alerts    │      │              │    │             │ │
│  │  - Config    │      │  - Monitor   │    │  - Profile  │ │
│  │  - Testing   │      │  - Detect    │    │  - Contacts │ │
│  └──────┬───────┘      └──────┬───────┘    └──────┬──────┘ │
│         │                     │                    │         │
│         └─────────────────────┼────────────────────┘         │
│                               │                              │
│  ┌────────────────────────────┼────────────────────────┐    │
│  │         Core Detection Engine                       │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │                                                      │    │
│  │  ┌──────────────┐    ┌──────────────┐             │    │
│  │  │    Voice     │    │   Context    │             │    │
│  │  │   Processor  │───►│   Analyzer   │             │    │
│  │  │              │    │              │             │    │
│  │  │ - Audio      │    │ - Tone       │             │    │
│  │  │ - Features   │    │ - Urgency    │             │    │
│  │  │ - Noise      │    │ - Background │             │    │
│  │  └──────┬───────┘    └──────┬───────┘             │    │
│  │         │                    │                      │    │
│  │         └────────┬───────────┘                      │    │
│  │                  │                                  │    │
│  │         ┌────────▼────────┐                        │    │
│  │         │   AI Classifier  │                        │    │
│  │         │                  │                        │    │
│  │         │ - TF Lite Model  │                        │    │
│  │         │ - Confidence     │                        │    │
│  │         │ - Threshold      │                        │    │
│  │         └────────┬─────────┘                        │    │
│  │                  │                                  │    │
│  └──────────────────┼──────────────────────────────────┘    │
│                     │                                        │
│  ┌──────────────────▼──────────────────────────────────┐    │
│  │         Emergency Response Coordinator              │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │                                                      │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │    │
│  │  │ Location │  │  Alert   │  │    Session       │ │    │
│  │  │ Service  │  │ Manager  │  │    Manager       │ │    │
│  │  │          │  │          │  │                  │ │    │
│  │  │ - GPS    │  │ - Queue  │  │ - Countdown      │ │    │
│  │  │ - Cache  │  │ - Retry  │  │ - Cancellation   │ │    │
│  │  │ - Format │  │ - Multi  │  │ - Confirmation   │ │    │
│  │  └──────────┘  └────┬─────┘  └──────────────────┘ │    │
│  │                     │                              │    │
│  └─────────────────────┼──────────────────────────────┘    │
│                        │                                    │
│  ┌─────────────────────▼────────────────────────────────┐  │
│  │         Notification Dispatcher                      │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │                                                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │  │
│  │  │   SMS    │  │   Push   │  │   Phone Call     │  │  │
│  │  │ Channel  │  │ Channel  │  │    Channel       │  │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Data Layer                               │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │                                                        │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │  │
│  │  │ SQLite   │  │ Encrypted│  │   Keychain/      │   │  │
│  │  │ Database │  │  Files   │  │   Keystore       │   │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

1. **Voice Monitoring**: Background service continuously captures audio through Voice Processor
2. **Feature Extraction**: Voice Processor extracts audio features and filters noise
3. **Context Analysis**: Context Analyzer evaluates tone, urgency, and environmental factors
4. **AI Classification**: AI Classifier generates confidence score for emergency detection
5. **Threshold Evaluation**: If confidence exceeds threshold, Emergency Response Coordinator is triggered
6. **Session Initiation**: Session Manager starts countdown and displays cancellation UI
7. **Location Capture**: Location Service captures current GPS coordinates
8. **Alert Preparation**: Alert Manager prepares notification payload with location and context
9. **Multi-Channel Dispatch**: Notification Dispatcher sends alerts via SMS, push, and phone call
10. **Acknowledgment Tracking**: System tracks which contacts have acknowledged the alert

## Components and Interfaces

### 1. Voice Processor

**Responsibility**: Capture and preprocess audio input for emergency detection

**Interface**:
```typescript
interface VoiceProcessor {
  // Start continuous audio monitoring
  startMonitoring(config: MonitoringConfig): Promise<void>
  
  // Stop audio monitoring
  stopMonitoring(): Promise<void>
  
  // Process audio buffer and extract features
  processAudioBuffer(buffer: AudioBuffer): AudioFeatures
  
  // Apply noise reduction and filtering
  filterNoise(features: AudioFeatures): AudioFeatures
  
  // Get current monitoring status
  getStatus(): MonitoringStatus
}

interface MonitoringConfig {
  sampleRate: number          // Audio sample rate (e.g., 16000 Hz)
  bufferSize: number          // Buffer size in samples
  batteryMode: BatteryMode    // Normal or BatterySaver
}

interface AudioFeatures {
  mfcc: number[]              // Mel-frequency cepstral coefficients
  energy: number              // Audio energy level
  zeroCrossingRate: number    // Zero crossing rate
  spectralCentroid: number    // Spectral centroid
  timestamp: number           // Capture timestamp
}

enum BatteryMode {
  Normal,
  BatterySaver
}

interface MonitoringStatus {
  isActive: boolean
  batteryMode: BatteryMode
  lastProcessedTime: number
}
```

**Implementation Notes**:
- Uses platform-specific audio APIs (AVAudioEngine for iOS, AudioRecord for Android)
- Implements circular buffer for continuous audio capture
- Applies voice activity detection (VAD) to reduce unnecessary processing
- Adjusts monitoring frequency based on battery mode (continuous in Normal, every 5 seconds in BatterySaver)

### 2. Context Analyzer

**Responsibility**: Analyze contextual factors to improve detection accuracy

**Interface**:
```typescript
interface ContextAnalyzer {
  // Analyze audio context for emergency indicators
  analyzeContext(features: AudioFeatures, audioBuffer: AudioBuffer): ContextAnalysis
  
  // Detect tone and urgency in voice
  detectToneUrgency(audioBuffer: AudioBuffer): ToneAnalysis
  
  // Analyze background audio for context
  analyzeBackground(audioBuffer: AudioBuffer): BackgroundAnalysis
}

interface ContextAnalysis {
  toneAnalysis: ToneAnalysis
  backgroundAnalysis: BackgroundAnalysis
  overallUrgency: number      // 0-1 urgency score
}

interface ToneAnalysis {
  pitch: number               // Voice pitch (Hz)
  pitchVariation: number      // Pitch variation (indicates stress)
  speakingRate: number        // Words per minute
  volumeLevel: number         // Volume level (dB)
  stressIndicators: number    // Stress score 0-1
}

interface BackgroundAnalysis {
  noiseLevel: number          // Background noise level
  hasMultipleSpeakers: boolean // Multiple voices detected
  environmentType: EnvironmentType
}

enum EnvironmentType {
  Quiet,
  Moderate,
  Noisy,
  Outdoor,
  Vehicle
}
```

**Implementation Notes**:
- Uses pitch detection algorithms (e.g., YIN algorithm)
- Implements speaker diarization for multiple speaker detection
- Uses lightweight CNN for environment classification
- Combines multiple signals to generate urgency score

### 3. AI Classifier

**Responsibility**: Classify audio input as emergency or non-emergency using ML model

**Interface**:
```typescript
interface AIClassifier {
  // Initialize and load the ML model
  initialize(): Promise<void>
  
  // Classify audio features as emergency or not
  classify(features: AudioFeatures, context: ContextAnalysis): ClassificationResult
  
  // Update model with user feedback (adaptive learning)
  updateWithFeedback(features: AudioFeatures, isEmergency: boolean): Promise<void>
  
  // Get model metadata
  getModelInfo(): ModelInfo
}

interface ClassificationResult {
  isEmergency: boolean
  confidenceScore: number     // 0-1 confidence
  detectedPhrases: string[]   // Detected emergency phrases
  processingTime: number      // Time taken (ms)
}

interface ModelInfo {
  version: string
  lastUpdated: number
  supportedLanguages: string[]
  phraseCount: number
}
```

**Implementation Notes**:
- Uses TensorFlow Lite model with quantization for efficiency
- Model architecture: CNN + LSTM for temporal patterns
- Trained on emergency phrase dataset with contextual variations
- Implements on-device federated learning for personalization
- Model size: ~10MB compressed

### 4. Emergency Response Coordinator

**Responsibility**: Coordinate emergency response workflow from detection to notification

**Interface**:
```typescript
interface EmergencyResponseCoordinator {
  // Handle emergency detection event
  handleEmergencyDetection(
    classification: ClassificationResult,
    audioBuffer: AudioBuffer
  ): Promise<EmergencySession>
  
  // Cancel ongoing emergency session
  cancelEmergency(sessionId: string): Promise<void>
  
  // Manually confirm emergency
  confirmEmergency(sessionId: string): Promise<void>
  
  // Get active emergency session
  getActiveSession(): EmergencySession | null
}

interface EmergencySession {
  sessionId: string
  detectionTime: number
  countdownEndTime: number
  status: SessionStatus
  location: LocationData | null
  audioClip: string | null    // Path to stored audio
  classification: ClassificationResult
}

enum SessionStatus {
  CountdownActive,
  Cancelled,
  Confirmed,
  AlertsSent,
  Completed
}
```

**Implementation Notes**:
- Implements state machine for session lifecycle
- Coordinates between Location Service, Alert Manager, and Session Manager
- Stores audio clip securely for evidence
- Handles race conditions between cancellation and confirmation

### 5. Location Service

**Responsibility**: Capture and format user location data

**Interface**:
```typescript
interface LocationService {
  // Get current location
  getCurrentLocation(): Promise<LocationData>
  
  // Get last known location (for offline scenarios)
  getLastKnownLocation(): LocationData | null
  
  // Start continuous location tracking
  startTracking(): Promise<void>
  
  // Stop location tracking
  stopTracking(): void
  
  // Generate shareable map link
  generateMapLink(location: LocationData): string
  
  // Format location for human reading
  formatLocationText(location: LocationData): string
}

interface LocationData {
  latitude: number
  longitude: number
  altitude: number | null
  accuracy: number            // Accuracy radius in meters
  timestamp: number
  address: string | null      // Reverse geocoded address (if available)
}
```

**Implementation Notes**:
- Uses high-accuracy GPS mode during emergency sessions
- Caches last known location every 5 minutes
- Implements reverse geocoding with offline fallback
- Generates Google Maps / Apple Maps links based on platform
- Handles location permission states gracefully

### 6. Session Manager

**Responsibility**: Manage emergency session lifecycle and countdown

**Interface**:
```typescript
interface SessionManager {
  // Start new emergency session with countdown
  startSession(
    classification: ClassificationResult,
    countdownDuration: number
  ): EmergencySession
  
  // Cancel active session
  cancelSession(sessionId: string): void
  
  // Confirm emergency immediately
  confirmSession(sessionId: string): void
  
  // Get countdown remaining time
  getCountdownRemaining(sessionId: string): number
  
  // Register countdown callback
  onCountdownTick(callback: (remaining: number) => void): void
  
  // Register countdown completion callback
  onCountdownComplete(callback: (sessionId: string) => void): void
}
```

**Implementation Notes**:
- Uses high-priority timer for accurate countdown
- Displays full-screen cancellation UI during countdown
- Provides haptic feedback every second during countdown
- Plays escalating alert sound during countdown
- Prevents device sleep during active session

### 7. Alert Manager

**Responsibility**: Prepare and queue emergency alerts

**Interface**:
```typescript
interface AlertManager {
  // Create alert payload for emergency
  createAlert(
    session: EmergencySession,
    location: LocationData,
    contact: EmergencyContact
  ): AlertPayload
  
  // Queue alert for sending
  queueAlert(alert: AlertPayload): Promise<void>
  
  // Get pending alerts
  getPendingAlerts(): AlertPayload[]
  
  // Mark alert as sent
  markAlertSent(alertId: string): void
  
  // Mark alert as acknowledged
  markAlertAcknowledged(alertId: string, contactId: string): void
}

interface AlertPayload {
  alertId: string
  sessionId: string
  contactId: string
  message: string
  location: LocationData
  mapLink: string
  timestamp: number
  priority: AlertPriority
  channels: NotificationChannel[]
}

enum AlertPriority {
  Critical,
  High,
  Normal
}

enum NotificationChannel {
  SMS,
  Push,
  PhoneCall
}
```

**Implementation Notes**:
- Generates personalized message including user name and location
- Includes medical information if configured
- Implements retry queue with exponential backoff
- Persists queue to database for reliability
- Tracks acknowledgment status per contact

### 8. Notification Dispatcher

**Responsibility**: Send alerts through multiple notification channels

**Interface**:
```typescript
interface NotificationDispatcher {
  // Send alert through all configured channels
  sendAlert(alert: AlertPayload): Promise<SendResult>
  
  // Send SMS notification
  sendSMS(phoneNumber: string, message: string): Promise<boolean>
  
  // Send push notification
  sendPush(deviceToken: string, payload: PushPayload): Promise<boolean>
  
  // Initiate phone call
  initiateCall(phoneNumber: string): Promise<boolean>
  
  // Retry failed notification
  retryNotification(alertId: string, channel: NotificationChannel): Promise<boolean>
}

interface SendResult {
  alertId: string
  results: ChannelResult[]
  overallSuccess: boolean
}

interface ChannelResult {
  channel: NotificationChannel
  success: boolean
  error: string | null
  timestamp: number
}

interface PushPayload {
  title: string
  body: string
  data: Record<string, any>
  priority: string
}
```

**Implementation Notes**:
- Attempts all channels in parallel for speed
- SMS: Uses platform telephony APIs (MessageComposer for iOS, SmsManager for Android)
- Push: Uses FCM for Android, APNs for iOS
- Phone Call: Uses platform call APIs with emergency bypass
- Implements retry logic with 3 attempts per channel
- Queues failed notifications for retry when connectivity restored

### 9. Settings Manager

**Responsibility**: Manage user configuration and emergency profile

**Interface**:
```typescript
interface SettingsManager {
  // Get emergency profile
  getProfile(): EmergencyProfile
  
  // Update emergency profile
  updateProfile(profile: Partial<EmergencyProfile>): Promise<void>
  
  // Add emergency contact
  addContact(contact: EmergencyContact): Promise<void>
  
  // Remove emergency contact
  removeContact(contactId: string): Promise<void>
  
  // Update detection threshold
  updateThreshold(threshold: number): Promise<void>
  
  // Sync profile to cloud
  syncProfile(): Promise<void>
}

interface EmergencyProfile {
  userId: string
  contacts: EmergencyContact[]
  detectionThreshold: number
  countdownDuration: number
  enabledPhraseCategories: string[]
  medicalInfo: MedicalInfo | null
  language: string
  batteryMode: BatteryMode
  adaptiveLearning: boolean
}

interface EmergencyContact {
  contactId: string
  name: string
  phoneNumber: string
  email: string | null
  relationship: string
  priority: number            // 1-10, lower is higher priority
  notificationChannels: NotificationChannel[]
}

interface MedicalInfo {
  bloodType: string | null
  allergies: string[]
  medications: string[]
  conditions: string[]
  emergencyNotes: string | null
}
```

**Implementation Notes**:
- Stores profile in encrypted SQLite database
- Validates contact information (phone number format, etc.)
- Enforces constraints (1-10 contacts, threshold 0.5-0.95)
- Syncs to cloud backup when connectivity available
- Implements conflict resolution for multi-device sync

### 10. Data Storage Layer

**Responsibility**: Persist and retrieve application data securely

**Interface**:
```typescript
interface DataStorage {
  // Profile operations
  saveProfile(profile: EmergencyProfile): Promise<void>
  loadProfile(userId: string): Promise<EmergencyProfile | null>
  
  // Session operations
  saveSession(session: EmergencySession): Promise<void>
  loadSession(sessionId: string): Promise<EmergencySession | null>
  getRecentSessions(limit: number): Promise<EmergencySession[]>
  
  // Audio operations
  saveAudioClip(sessionId: string, audioData: ArrayBuffer): Promise<string>
  loadAudioClip(path: string): Promise<ArrayBuffer>
  deleteAudioClip(path: string): Promise<void>
  
  // Alert operations
  saveAlert(alert: AlertPayload): Promise<void>
  loadPendingAlerts(): Promise<AlertPayload[]>
  updateAlertStatus(alertId: string, status: string): Promise<void>
  
  // Cleanup operations
  deleteOldSessions(olderThan: number): Promise<void>
  deleteOldAudioClips(olderThan: number): Promise<void>
}
```

**Implementation Notes**:
- Uses SQLite for structured data with WAL mode for concurrency
- Encrypts audio files using AES-256 with device-specific key
- Stores encryption keys in platform keychain/keystore
- Implements automatic cleanup of old data (7 days default)
- Uses transactions for data consistency
- Implements database migrations for version updates

## Data Models

### Database Schema

```sql
-- Emergency Profile
CREATE TABLE profiles (
  user_id TEXT PRIMARY KEY,
  detection_threshold REAL NOT NULL,
  countdown_duration INTEGER NOT NULL,
  language TEXT NOT NULL,
  battery_mode TEXT NOT NULL,
  adaptive_learning INTEGER NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

-- Emergency Contacts
CREATE TABLE contacts (
  contact_id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  name TEXT NOT NULL,
  phone_number TEXT NOT NULL,
  email TEXT,
  relationship TEXT,
  priority INTEGER NOT NULL,
  notification_channels TEXT NOT NULL, -- JSON array
  created_at INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES profiles(user_id)
);

-- Medical Information
CREATE TABLE medical_info (
  user_id TEXT PRIMARY KEY,
  blood_type TEXT,
  allergies TEXT,              -- JSON array
  medications TEXT,            -- JSON array
  conditions TEXT,             -- JSON array
  emergency_notes TEXT,
  FOREIGN KEY (user_id) REFERENCES profiles(user_id)
);

-- Emergency Sessions
CREATE TABLE sessions (
  session_id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  detection_time INTEGER NOT NULL,
  countdown_end_time INTEGER NOT NULL,
  status TEXT NOT NULL,
  confidence_score REAL NOT NULL,
  detected_phrases TEXT,       -- JSON array
  audio_clip_path TEXT,
  latitude REAL,
  longitude REAL,
  altitude REAL,
  accuracy REAL,
  address TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES profiles(user_id)
);

-- Alert Queue
CREATE TABLE alerts (
  alert_id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  contact_id TEXT NOT NULL,
  message TEXT NOT NULL,
  map_link TEXT NOT NULL,
  priority TEXT NOT NULL,
  channels TEXT NOT NULL,      -- JSON array
  status TEXT NOT NULL,
  retry_count INTEGER DEFAULT 0,
  last_retry_time INTEGER,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  FOREIGN KEY (session_id) REFERENCES sessions(session_id),
  FOREIGN KEY (contact_id) REFERENCES contacts(contact_id)
);

-- Alert Results
CREATE TABLE alert_results (
  result_id TEXT PRIMARY KEY,
  alert_id TEXT NOT NULL,
  channel TEXT NOT NULL,
  success INTEGER NOT NULL,
  error TEXT,
  timestamp INTEGER NOT NULL,
  FOREIGN KEY (alert_id) REFERENCES alerts(alert_id)
);

-- Phrase Categories
CREATE TABLE phrase_categories (
  category_id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  enabled INTEGER NOT NULL,
  user_id TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES profiles(user_id)
);

-- Detection Logs (for testing and debugging)
CREATE TABLE detection_logs (
  log_id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  timestamp INTEGER NOT NULL,
  confidence_score REAL NOT NULL,
  detected_phrases TEXT,       -- JSON array
  was_emergency INTEGER NOT NULL,
  context_data TEXT,           -- JSON object
  FOREIGN KEY (user_id) REFERENCES profiles(user_id)
);

-- Indexes for performance
CREATE INDEX idx_sessions_user_time ON sessions(user_id, detection_time);
CREATE INDEX idx_alerts_status ON alerts(status);
CREATE INDEX idx_alerts_session ON alerts(session_id);
CREATE INDEX idx_detection_logs_user_time ON detection_logs(user_id, timestamp);
```

### File Storage Structure

```
/app_data/
  /users/
    /{user_id}/
      /audio/
        /{session_id}.enc       # Encrypted audio clips
      /models/
        /emergency_model.tflite # TensorFlow Lite model
        /model_metadata.json    # Model version and info
      /cache/
        /location_cache.json    # Cached location data
        /map_tiles/             # Offline map tiles (optional)
```

### Configuration Files

```json
// model_metadata.json
{
  "version": "1.2.0",
  "lastUpdated": 1704067200000,
  "supportedLanguages": ["en", "es", "fr", "de"],
  "phraseCount": 25,
  "modelSize": 10485760,
  "accuracy": 0.97,
  "falsePositiveRate": 0.008
}

// location_cache.json
{
  "lastKnownLocation": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "altitude": 52.0,
    "accuracy": 10.0,
    "timestamp": 1704067200000,
    "address": "123 Main St, San Francisco, CA 94102"
  },
  "locationHistory": [
    // Last 10 locations for pattern analysis
  ]
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Offline Voice Processing

*For any* voice input, when network connectivity is disabled, the Emergency_Detector should successfully process the input and generate a classification result without making any network requests.

**Validates: Requirements 1.1, 11.1**

### Property 2: Language-Specific Recognition

*For any* emergency phrase in a supported language, when the phrase is spoken and the user's configured language matches, the Emergency_Detector should recognize the phrase with a confidence score above 0.

**Validates: Requirements 1.3**

### Property 3: Processing Time Bound

*For any* voice input, the Emergency_Detector should complete processing and return a classification result within 2 seconds.

**Validates: Requirements 1.4**

### Property 4: Confidence Score Range

*For any* voice input analyzed by the AI Classifier, the generated confidence score should be between 0 and 1 inclusive.

**Validates: Requirements 2.1**

### Property 5: Threshold-Based Triggering

*For any* confidence score and detection threshold, an emergency alert should be triggered if and only if the confidence score exceeds the threshold.

**Validates: Requirements 2.2**

### Property 6: Adaptive Learning Feedback

*For any* classification result, when user feedback is provided (correct/incorrect), the system should update its model state and the feedback should be persisted.

**Validates: Requirements 2.5**

### Property 7: Location Capture Time Bound

*For any* emergency detection event, the Location_Service should capture location data within 3 seconds of the detection.

**Validates: Requirements 3.1**

### Property 8: Location Data Completeness

*For any* location capture, the resulting LocationData should include latitude, longitude, accuracy, and timestamp fields with valid values.

**Validates: Requirements 3.2**

### Property 9: Map Link Generation

*For any* valid LocationData, the Location_Service should generate a shareable map link that contains the latitude and longitude coordinates.

**Validates: Requirements 3.5**

### Property 10: Alert Content Completeness

*For any* emergency alert sent to a contact, the alert payload should include location data, timestamp, emergency type, and a map link.

**Validates: Requirements 3.4, 4.4**

### Property 11: Multi-Contact Notification

*For any* emergency session with N configured emergency contacts, the Notification_System should attempt to send alerts to all N contacts within 5 seconds.

**Validates: Requirements 4.1**

### Property 12: Multi-Channel Notification

*For any* emergency alert with configured notification channels, the Notification_Dispatcher should attempt to send the alert through all configured channels (SMS, push, phone call).

**Validates: Requirements 4.2**

### Property 13: Notification Retry Logic

*For any* failed notification attempt, the Notification_System should retry up to 3 times with exponential backoff delays between attempts.

**Validates: Requirements 4.3**

### Property 14: Acknowledgment Propagation

*For any* emergency session with multiple contacts, when one contact acknowledges the alert, all other contacts should receive a notification about the acknowledgment.

**Validates: Requirements 4.5**

### Property 15: Battery Mode Adaptation

*For any* Voice_Monitor state, when the device battery mode changes (Normal ↔ BatterySaver), the monitoring frequency should adjust accordingly and revert when the mode changes back.

**Validates: Requirements 5.2, 5.3**

### Property 16: Local Voice Processing

*For any* voice processing operation, the system should not make any network requests to external servers during the processing.

**Validates: Requirements 6.1**

### Property 17: Normal Operation Privacy

*For any* voice input processed during normal operation (no emergency detected), no audio files should be created or stored on the device.

**Validates: Requirements 6.2**

### Property 18: Limited Audio Storage

*For any* emergency detection event, the stored audio clip should be exactly 10 seconds in duration (or less if detection occurred within 10 seconds of app start).

**Validates: Requirements 6.3**

### Property 19: Audio Encryption Round-Trip

*For any* audio data stored during an emergency, encrypting then decrypting the data should produce the original audio data.

**Validates: Requirements 6.4**

### Property 20: Automatic Audio Cleanup

*For any* stored audio clip older than 7 days (unless marked for retention), the cleanup process should delete the audio file.

**Validates: Requirements 6.5**

### Property 21: Profile Encryption Round-Trip

*For any* emergency profile data (contacts, medical info), encrypting then decrypting the data should produce the original profile data.

**Validates: Requirements 6.6**

### Property 22: Countdown Initiation

*For any* emergency detection event, the Session_Manager should initiate a countdown with duration equal to the user's configured countdown duration.

**Validates: Requirements 7.1**

### Property 23: Cancellation Prevents Alerts

*For any* active emergency session, when the user cancels during the countdown period, no alerts should be sent to any emergency contacts.

**Validates: Requirements 7.3**

### Property 24: Countdown Expiration Triggers Alerts

*For any* active emergency session, when the countdown expires without cancellation, alerts should be sent to all configured emergency contacts.

**Validates: Requirements 7.4**

### Property 25: Manual Confirmation Bypasses Countdown

*For any* active emergency session, when the user manually confirms the emergency, alerts should be sent immediately without waiting for countdown expiration.

**Validates: Requirements 7.5**

### Property 26: Profile Validation Constraints

*For any* profile update operation, the system should enforce: 1-10 emergency contacts, detection threshold between 0.5-0.95, and countdown duration between 10-60 seconds. Invalid values should be rejected.

**Validates: Requirements 8.1, 8.2, 8.5**

### Property 27: Medical Information Round-Trip

*For any* medical information (allergies, medications, conditions), storing then retrieving the data should produce the original medical information.

**Validates: Requirements 8.3**

### Property 28: Phrase Category Configuration

*For any* emergency phrase category, the user should be able to enable or disable it, and the setting should persist across app restarts.

**Validates: Requirements 8.4**

### Property 29: Cross-Device Profile Sync

*For any* profile change made on one device, when the user logs in on another device with the same account, the profile should reflect the changes.

**Validates: Requirements 9.3**

### Property 30: Voice Command Execution

*For any* supported voice command (enable, disable, manual trigger), when the command is spoken, the corresponding action should be executed.

**Validates: Requirements 10.1**

### Property 31: Haptic Feedback on Detection

*For any* emergency detection event, the system should trigger haptic feedback on the device.

**Validates: Requirements 10.2**

### Property 32: Gesture-Based Triggering

*For any* predefined emergency gesture (e.g., device shake), when gesture detection is enabled and the gesture is performed, an emergency session should be initiated.

**Validates: Requirements 10.5**

### Property 33: Profile Sync on Connectivity

*For any* profile configuration change made while offline, when internet connectivity becomes available, the changes should be synchronized to cloud backup.

**Validates: Requirements 11.2**

### Property 34: Failed Message Queuing

*For any* notification that fails to send due to connectivity issues, the message should be added to a retry queue and attempted again when connectivity is restored.

**Validates: Requirements 11.3**

### Property 35: WiFi-Only Model Updates

*For any* model update operation, the download should only proceed when the device is connected to WiFi (not cellular data).

**Validates: Requirements 11.5**

### Property 36: Test Mode Alert Prevention

*For any* emergency detection event that occurs while test mode is active, no real alerts should be sent to emergency contacts.

**Validates: Requirements 12.1**

### Property 37: Test Mode Event Logging

*For any* detection event that occurs in test mode, the event should be logged with timestamp, confidence score, and detected phrases.

**Validates: Requirements 12.3**

### Property 38: Test Contact Notification

*For any* test notification sent to an emergency contact, the notification should be clearly marked as a test and should not trigger emergency response.

**Validates: Requirements 12.4**

### Property 39: Test Mode Auto-Exit

*For any* test mode session, if no user interaction occurs for 10 minutes, the system should automatically exit test mode and return to normal operation.

**Validates: Requirements 12.5**

## Error Handling

### Error Categories

**1. Voice Processing Errors**
- Microphone access denied: Display permission request with explanation
- Audio buffer overflow: Log warning, continue with next buffer
- Model inference failure: Retry once, then log error and continue monitoring
- Unsupported audio format: Convert to supported format or skip buffer

**2. Location Errors**
- GPS unavailable: Use last known location with timestamp and accuracy warning
- Location permission denied: Display permission request, continue with emergency without location
- Location timeout: Use cached location if available, otherwise proceed without location
- Invalid coordinates: Validate and sanitize, use fallback if validation fails

**3. Notification Errors**
- SMS send failure: Retry with exponential backoff, queue for later if persistent
- Push notification failure: Retry, fall back to SMS if push unavailable
- Phone call failure: Log error, attempt other channels
- All channels failed: Queue for retry when connectivity restored, display error to user

**4. Storage Errors**
- Database write failure: Retry transaction, log error if persistent
- Encryption failure: Log critical error, do not store unencrypted data
- Disk full: Delete old logs and audio clips, retry operation
- Database corruption: Attempt recovery, restore from backup if available

**5. Network Errors**
- Sync failure: Queue changes for retry when connectivity restored
- Model download failure: Retry with exponential backoff, use existing model
- Cloud backup failure: Queue for retry, maintain local data
- Timeout: Cancel operation, retry with longer timeout

**6. Configuration Errors**
- Invalid contact data: Validate and reject with specific error message
- Invalid threshold: Clamp to valid range (0.5-0.95) with warning
- Missing required fields: Prompt user to complete configuration
- Sync conflict: Use last-write-wins strategy with timestamp comparison

### Error Recovery Strategies

**Graceful Degradation**:
- Core emergency detection continues even if secondary features fail
- Location unavailable → proceed without location
- Notification channel unavailable → use alternative channels
- Sync unavailable → operate with local data

**Retry Mechanisms**:
- Exponential backoff: 1s, 2s, 4s for transient failures
- Maximum retry attempts: 3 for critical operations
- Persistent queue: Failed notifications queued for later retry
- Circuit breaker: Stop retrying after repeated failures, resume after cooldown

**User Notification**:
- Critical errors: Full-screen alert with action required
- Important errors: Notification with option to view details
- Minor errors: Log only, no user interruption
- Error context: Provide specific, actionable error messages

**Logging and Monitoring**:
- Error severity levels: Critical, Error, Warning, Info, Debug
- Structured logging: Include timestamp, component, error code, context
- Local log retention: 7 days of logs for debugging
- Crash reporting: Capture and report unhandled exceptions

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property-based tests**: Verify universal properties across all inputs using randomized testing

Both approaches are complementary and necessary. Unit tests catch concrete bugs and validate specific scenarios, while property-based tests verify general correctness across a wide range of inputs.

### Property-Based Testing Configuration

**Framework Selection**:
- **JavaScript/TypeScript**: fast-check library
- **Swift (iOS)**: SwiftCheck library
- **Kotlin (Android)**: Kotest property testing

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: sos-emergency-detection, Property {number}: {property_text}`

**Example Property Test Structure**:

```typescript
// Example using fast-check for TypeScript
import fc from 'fast-check';

describe('Feature: sos-emergency-detection, Property 4: Confidence Score Range', () => {
  it('should generate confidence scores between 0 and 1 for any voice input', () => {
    fc.assert(
      fc.property(
        fc.array(fc.float(), { minLength: 100, maxLength: 1000 }), // Random audio features
        (audioFeatures) => {
          const result = aiClassifier.classify(audioFeatures);
          return result.confidenceScore >= 0 && result.confidenceScore <= 1;
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Strategy

**Focus Areas**:
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, null/undefined)
- Error conditions and exception handling
- Integration points between components
- Platform-specific behavior

**Coverage Goals**:
- Core detection logic: 90%+ coverage
- Data models and storage: 85%+ coverage
- UI components: 70%+ coverage (focus on logic, not rendering)
- Error handling paths: 80%+ coverage

**Test Organization**:
```
/tests/
  /unit/
    /voice-processor/
    /ai-classifier/
    /location-service/
    /notification-dispatcher/
    /session-manager/
    /data-storage/
  /property/
    /detection-properties.test.ts
    /notification-properties.test.ts
    /storage-properties.test.ts
    /session-properties.test.ts
  /integration/
    /emergency-flow.test.ts
    /offline-operation.test.ts
    /multi-device-sync.test.ts
  /e2e/
    /ios/
    /android/
```

### Integration Testing

**Key Integration Scenarios**:
1. End-to-end emergency detection flow (voice → detection → location → notification)
2. Offline operation with network disabled
3. Battery mode transitions during active monitoring
4. Multi-device profile synchronization
5. Background service lifecycle (start, stop, restart)
6. Permission handling across platforms

### Platform-Specific Testing

**iOS Testing**:
- XCTest framework for unit tests
- XCUITest for UI automation
- Test on iOS 14, 15, 16, 17 simulators
- Test on physical devices for background behavior
- Test with VoiceOver for accessibility

**Android Testing**:
- JUnit for unit tests
- Espresso for UI automation
- Test on Android 9, 10, 11, 12, 13, 14 emulators
- Test on physical devices for background behavior
- Test with TalkBack for accessibility

### Performance Testing

**Metrics to Monitor**:
- Voice processing latency (target: <2s)
- Location capture time (target: <3s)
- Notification send time (target: <5s)
- Battery consumption (target: <5% per hour)
- Memory usage (target: <100MB)
- App startup time (target: <3s)

**Load Testing**:
- Continuous monitoring for 24 hours
- Rapid emergency detections (multiple per minute)
- Large contact lists (10 contacts)
- Multiple simultaneous notifications

### Security Testing

**Security Test Cases**:
- Verify audio data is not transmitted over network
- Verify stored audio is encrypted (cannot be read without decryption)
- Verify profile data is encrypted in database
- Verify encryption keys are stored in secure keychain/keystore
- Verify no sensitive data in logs
- Verify proper permission handling
- Penetration testing for notification system

### Accessibility Testing

**Accessibility Validation**:
- Screen reader compatibility (VoiceOver, TalkBack)
- Voice command functionality
- High contrast mode
- Haptic feedback
- Gesture detection
- Keyboard navigation (where applicable)

### Test Data Generation

**Property Test Generators**:
- Random audio features (MFCC arrays, energy levels)
- Random location data (valid lat/long ranges)
- Random emergency profiles (1-10 contacts, valid thresholds)
- Random confidence scores (0-1 range)
- Random phone numbers (valid formats)
- Random timestamps (past and present)

**Edge Case Generators**:
- Empty inputs
- Boundary values (exactly 0, exactly 1, exactly 10 contacts)
- Invalid inputs (negative values, out of range)
- Null/undefined values
- Very large inputs (stress testing)

### Continuous Integration

**CI Pipeline**:
1. Lint and format check
2. Unit tests (all platforms)
3. Property-based tests (100 iterations)
4. Integration tests
5. Build iOS and Android apps
6. Run platform-specific tests on simulators/emulators
7. Security scan
8. Performance benchmarks
9. Generate coverage report

**Quality Gates**:
- All tests must pass
- Code coverage >80%
- No critical security vulnerabilities
- Performance benchmarks within targets
- No accessibility violations

### Manual Testing Checklist

**Pre-Release Testing**:
- [ ] Test on physical iOS device (latest and oldest supported versions)
- [ ] Test on physical Android device (latest and oldest supported versions)
- [ ] Test in airplane mode (offline operation)
- [ ] Test with low battery (<20%)
- [ ] Test with poor GPS signal
- [ ] Test with no GPS (indoor)
- [ ] Test background monitoring for 1 hour
- [ ] Test emergency detection with real voice
- [ ] Test false positive rate with normal conversation
- [ ] Test all notification channels (SMS, push, call)
- [ ] Test cancellation during countdown
- [ ] Test manual confirmation
- [ ] Test with screen reader enabled
- [ ] Test voice commands
- [ ] Test gesture detection
- [ ] Test multi-device sync
- [ ] Test app restart after OS termination
- [ ] Test with different languages
- [ ] Test mode functionality
- [ ] Test contact management
- [ ] Test profile configuration

