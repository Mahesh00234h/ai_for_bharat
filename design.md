# Design Document: AI Memory Vault

## Overview

AI Memory Vault is a browser extension that captures, analyzes, and organizes AI conversations to provide continuous context across sessions and platforms. The system uses a modern browser extension architecture with Manifest V3 service workers, local-first storage with IndexedDB, and AI-powered conversation analysis to create structured memories that can be injected into new AI conversations.

The design prioritizes privacy, performance, and user control while providing seamless integration with popular AI platforms like ChatGPT, Claude, and Gemini.

## Hackathon MVP Scope

For the hackathon submission, the MVP focuses on the following core capabilities:

- Conversation capture from ChatGPT, Claude, and Gemini
- AI-powered summarization and key concept extraction  
- Project-based organization of memories
- Manual context injection into new AI conversations
- Local-first storage with optional cloud sync

Advanced features such as team collaboration, full-text semantic search, and complex conflict resolution are part of the extended design but not required for the initial MVP.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Browser Extension"
        SW[Service Worker]
        CS[Content Scripts]
        UI[Extension UI]
        ST[Storage Layer]
    end
    
    subgraph "AI Platforms"
        CGP[ChatGPT]
        CLD[Claude]
        GEM[Gemini]
    end
    
    subgraph "Storage"
        IDB[IndexedDB]
        CS_API[Chrome Storage API]
    end
    
    subgraph "External Services"
        AI_API[AI Analysis API]
        CLOUD[Cloud Sync]
    end
    
    CS --> CGP
    CS --> CLD  
    CS --> GEM
    CS <--> SW
    SW <--> UI
    SW <--> ST
    ST --> IDB
    ST --> CS_API
    SW --> AI_API
    SW --> CLOUD

The AI Analysis API is model-agnostic and can integrate with multiple LLM providers to avoid platform lock-in.
```

### Component Architecture

The system follows a layered architecture with clear separation of concerns:

1. **Presentation Layer**: Extension UI components (popup, options, side panel)
2. **Service Layer**: Background service worker managing events and coordination
3. **Content Layer**: Content scripts for platform-specific conversation extraction
4. **Data Layer**: Storage abstraction over IndexedDB and Chrome Storage API
5. **Integration Layer**: External AI analysis and cloud synchronization services

## Components and Interfaces

### Service Worker (Background Script)

**Responsibilities:**
- Event coordination and message routing
- AI analysis orchestration
- Cloud synchronization management
- Storage operations coordination

**Key Interfaces:**
```typescript
interface ServiceWorker {
  onConversationCaptured(conversation: RawConversation): Promise<void>
  onAnalysisRequested(memoryId: string): Promise<AnalysisResult>
  onSyncRequested(): Promise<SyncStatus>
  onContextInjectionRequested(memoryIds: string[]): Promise<string>
}
```

### Content Scripts

**Platform-Specific Extractors:**
- ChatGPT Content Script: Extracts conversations from OpenAI's interface
- Claude Content Script: Extracts conversations from Anthropic's interface  
- Gemini Content Script: Extracts conversations from Google's interface

**Common Interface:**
```typescript
interface ConversationExtractor {
  detectConversation(): boolean
  extractConversation(): RawConversation
  injectCaptureUI(): void
  cleanupUI(): void
}

interface RawConversation {
  id: string
  platform: 'chatgpt' | 'claude' | 'gemini'
  title: string
  messages: Message[]
  timestamp: Date
  url: string
}

interface Message {
  role: 'user' | 'assistant'
  content: string
  timestamp: Date
}
```

### AI Analyzer

**Responsibilities:**
- Conversation summarization using abstractive techniques
- Key concept and decision extraction
- Topic categorization and tagging
- Open question identification

**Interface:**
```typescript
interface AIAnalyzer {
  analyzeConversation(conversation: RawConversation): Promise<AnalysisResult>
}

interface AnalysisResult {
  summary: string
  keyConcepts: string[]
  decisions: Decision[]
  openQuestions: string[]
  topics: string[]
  category: ConversationCategory
}

interface Decision {
  description: string
  rationale: string
  alternatives: string[]
}

type ConversationCategory = 'programming' | 'learning' | 'research' | 'problem-solving' | 'creative' | 'other'
```

### Storage Engine

**Responsibilities:**
- Local data persistence using IndexedDB
- Data encryption and security
- Cloud synchronization coordination
- Data export and import operations

**Interface:**
```typescript
interface StorageEngine {
  storeMemory(memory: MemoryEntry): Promise<string>
  getMemory(id: string): Promise<MemoryEntry | null>
  searchMemories(query: SearchQuery): Promise<MemoryEntry[]>
  updateMemory(id: string, updates: Partial<MemoryEntry>): Promise<void>
  deleteMemory(id: string): Promise<void>
  exportData(filter?: ExportFilter): Promise<ExportData>
  importData(data: ImportData): Promise<ImportResult>
}

interface MemoryEntry {
  id: string
  conversation: RawConversation
  analysis: AnalysisResult
  project: string
  tags: string[]
  isShared: boolean
  createdAt: Date
  updatedAt: Date
  encryptedData?: string
}
```

### Context Injection Engine

**Responsibilities:**
- Memory selection and filtering
- Context formatting and optimization
- Deduplication and merging of related memories
- Output formatting for different AI platforms

**Interface:**
```typescript
interface ContextInjectionEngine {
  formatContext(memories: MemoryEntry[], options: FormatOptions): Promise<string>
  suggestRelevantMemories(query: string, projectId?: string): Promise<MemoryEntry[]>
  mergeMemories(memories: MemoryEntry[]): Promise<MergedContext>
}

interface FormatOptions {
  platform: 'chatgpt' | 'claude' | 'gemini' | 'generic'
  maxLength: number
  includeDecisions: boolean
  includeOpenQuestions: boolean
  format: 'markdown' | 'plain' | 'structured'
}
```

## Data Models

### Core Data Structures

**Memory Entry Schema:**
```typescript
interface MemoryEntry {
  // Identity
  id: string                    // UUID
  version: number              // For conflict resolution
  
  // Content
  conversation: RawConversation
  analysis: AnalysisResult
  
  // Organization
  project: string              // Project ID
  tags: string[]              // User-defined tags
  
  // Collaboration
  isShared: boolean           // Team visibility
  teamId?: string            // Team workspace ID
  permissions: Permission[]   // Access control
  
  // Metadata
  createdAt: Date
  updatedAt: Date
  lastAccessedAt: Date
  
  // Privacy
  isEncrypted: boolean
  encryptionKeyId?: string
}
```

**Project Schema:**
```typescript
interface Project {
  id: string
  name: string
  description: string
  color: string               // UI color coding
  isDefault: boolean
  memoryCount: number
  createdAt: Date
  updatedAt: Date
}
```

**Team Workspace Schema:**
```typescript
interface TeamWorkspace {
  id: string
  name: string
  description: string
  members: TeamMember[]
  sharedMemories: string[]    // Memory IDs
  permissions: TeamPermissions
  createdAt: Date
  updatedAt: Date
}

interface TeamMember {
  userId: string
  email: string
  role: 'owner' | 'admin' | 'member'
  joinedAt: Date
}
```

### Storage Schema Design

**IndexedDB Structure:**
- **memories**: Primary object store for MemoryEntry records
- **projects**: Project definitions and metadata
- **teams**: Team workspace information
- **sync_state**: Synchronization tracking and conflict resolution
- **search_index**: Full-text search index for performance

**Indexes:**
- memories: by project, by timestamp, by platform, by category
- search_index: by content hash, by keywords, by concepts

### Encryption Strategy

**Local Encryption:**
- AES-256-GCM for conversation content
- Key derivation using PBKDF2 with user-provided passphrase
- Separate encryption for shared vs. private memories
- Metadata remains unencrypted for search performance

**Cloud Encryption:**
- End-to-end encryption before cloud transmission
- Zero-knowledge architecture - cloud provider cannot decrypt
- Key management through secure key exchange protocols

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Conversation Detection Across Platforms
*For any* supported AI platform (ChatGPT, Claude, Gemini) and any valid conversation structure, the Browser_Extension should correctly detect conversation content and provide appropriate capture UI elements.
**Validates: Requirements 1.1, 1.2**

### Property 2: Complete Conversation Extraction
*For any* conversation capture operation, all conversation messages, metadata (timestamps, platform source), and thread structure should be preserved in the extracted RawConversation object.
**Validates: Requirements 1.3, 1.4**

### Property 3: Immediate Local Storage
*For any* captured conversation, the system should store it in local IndexedDB immediately, making it available for offline access without requiring network connectivity.
**Validates: Requirements 1.5, 5.1**

### Property 4: Comprehensive AI Analysis
*For any* captured conversation, the AI_Analyzer should produce a complete AnalysisResult containing summary, key concepts, decisions, open questions, topic categorization, and structured metadata—all generated only with explicit user authorization.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.6**

### Property 5: Project Assignment and Organization
*For any* memory entry, it should be assignable to projects, and the system should maintain proper organization, display grouping, and handle project lifecycle operations (create, rename, delete) while preserving data integrity.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 6: Context Injection Completeness
*For any* set of selected memories, the Context_Injection engine should format them into coherent, complete context that includes summaries, decisions, and background information, with intelligent merging and deduplication when multiple memories are selected.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 7: Local-First Operation
*For any* system operation (read, write, search, analyze), the system should function completely offline using local storage, with cloud sync being optional and not affecting core functionality.
**Validates: Requirements 5.2, 5.5**

### Property 8: Cloud Sync with Conflict Resolution
*For any* cloud synchronization operation, local data should be properly synced while preserving both versions during conflicts and allowing user resolution.
**Validates: Requirements 5.3, 5.4**

### Property 9: Team Collaboration Controls
*For any* team workspace operation, the system should properly manage team creation, member invitations, memory sharing visibility, change tracking, and access control enforcement.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 10: End-to-End Encryption
*For any* stored conversation data, it should be encrypted using industry-standard encryption both at rest and during cloud transmission, with user-controlled privacy settings.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

### Property 11: Data Portability
*For any* data export request, the system should provide complete data in standard formats (JSON, CSV, markdown) with selective filtering options and proper handling of import conflicts through merge/deduplication.
**Validates: Requirements 7.5, 10.1, 10.2, 10.3, 10.4, 10.5**

### Property 12: Performance and Resource Efficiency
*For any* browser extension operation, initialization should complete within 500ms, resource consumption should remain minimal, and updates should preserve user data while maintaining performance.
**Validates: Requirements 8.1, 8.4, 8.5**

### Property 13: User Interface Responsiveness
*For any* user interaction, the system should provide appropriate UI elements (toolbar access, capture feedback, progress indicators) and maintain intuitive, responsive interfaces.
**Validates: Requirements 8.2, 8.3**

### Property 14: Comprehensive Search Functionality
*For any* search query, the system should provide full-text search across all content with filtering capabilities (project, date, platform, content type), highlighted results with context snippets, and search assistance features.
**Validates: Requirements 9.1, 9.2, 9.3, 9.5**

### Property 15: Tag-Based Organization
*For any* memory entry, users should be able to add, modify, and organize memories using custom tags, with tags being searchable and usable for filtering.
**Validates: Requirements 9.4**

## Error Handling

### Conversation Extraction Errors
- **Platform Changes**: Graceful degradation when AI platforms modify their DOM structure
- **Partial Conversations**: Handle incomplete conversation threads with clear user feedback
- **Network Interruptions**: Retry mechanisms for failed capture operations
- **Invalid Content**: Validation and sanitization of extracted conversation data

### AI Analysis Failures
- **API Timeouts**: Fallback to cached analysis or user notification with retry options
- **Rate Limiting**: Queue management and user notification for analysis delays
- **Invalid Responses**: Validation of AI analysis results with fallback to basic metadata extraction
- **Privacy Violations**: Strict validation that analysis respects user privacy settings

### Storage and Sync Errors
- **Storage Quota**: Automatic cleanup of old data with user consent and export options
- **Encryption Failures**: Secure key recovery mechanisms and data integrity verification
- **Sync Conflicts**: Three-way merge algorithms with user-friendly conflict resolution UI
- **Data Corruption**: Integrity checks with automatic backup restoration

### Team Collaboration Errors
- **Permission Conflicts**: Clear error messages and suggested resolution paths
- **Network Partitions**: Offline-first design with eventual consistency guarantees
- **Member Removal**: Graceful handling of access revocation with data cleanup

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific platform conversation extraction examples
- Edge cases in AI analysis (empty conversations, malformed data)
- Error conditions and recovery mechanisms
- Integration points between components
- UI component behavior and user interactions

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs
- Comprehensive input coverage through randomization
- Data integrity across all operations
- Security and privacy guarantees
- Performance characteristics under load

### Property-Based Testing Configuration

**Framework Selection**: Use fast-check for TypeScript/JavaScript property-based testing as the design intent
**Test Configuration**: Target minimum 100 iterations per property test for comprehensive coverage
**Test Tagging**: Each property test should reference its design document property using the format:
`// Feature: ai-memory-vault, Property {number}: {property_text}`

**Example Property Test Structure** (design intent):
```typescript
// Feature: ai-memory-vault, Property 2: Complete Conversation Extraction
test('conversation extraction preserves all data', () => {
  fc.assert(fc.property(
    conversationGenerator(),
    (conversation) => {
      const extracted = extractConversation(conversation);
      return extracted.messages.length === conversation.messages.length &&
             extracted.metadata.timestamp !== null &&
             extracted.platform !== null;
    }
  ), { numRuns: 100 });
});
```

### Integration Testing

**Browser Extension Testing**:
- Cross-browser compatibility (Chrome, Firefox, Edge)
- Extension lifecycle testing (install, update, uninstall)
- Content script injection across different AI platforms
- Service worker event handling and persistence

**End-to-End Workflows**:
- Complete capture-to-injection workflows
- Team collaboration scenarios
- Data import/export round-trip testing
- Offline-to-online synchronization scenarios

### Security Testing

**Privacy Validation**:
- Encryption key management and rotation
- Data isolation between users and teams
- Privacy setting enforcement
- Secure data deletion verification

**Attack Surface Testing**:
- Content Security Policy compliance
- Cross-site scripting prevention
- Data injection attack prevention
- Privilege escalation testing