# Design Document: Viral Clip Optimizer

## Overview

The Viral Clip Optimizer is a pipeline-based system that processes long-form videos to identify high-virality short-form clips and generate platform-specific metadata. The system consists of four main stages:

1. **Video Input & Transcript Generation**: Accepts video files, validates duration, extracts audio, and generates timestamped transcripts using speech-to-text technology
2. **Segment Extraction & Scoring**: Segments transcripts into 20-60 second windows and scores each based on virality factors
3. **Ranking & Selection**: Ranks all segments by virality score and selects the top 5
4. **Platform Optimization**: Generates platform-specific metadata for YouTube Shorts, Instagram Reels, and TikTok for the highest-ranked segment

The design emphasizes modularity, allowing each component to be tested independently and enabling future enhancements like additional platforms or scoring factors.

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│  Video Input    │
│   Validator     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audio          │
│  Extractor      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Speech-to-Text │
│  Engine         │
│  (Whisper API)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcript     │
│  Segmenter      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Virality       │
│  Scoring Engine │
│  (LLM-based)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Segment        │
│  Ranker         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Platform       │
│  Optimization   │
│  Engine         │
│  (LLM-based)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Output         │
│  Formatter      │
└─────────────────┘
```

### Component Interaction Flow

1. **VideoInputValidator** validates video duration (30 min - 3 hours)
2. **AudioExtractor** extracts audio track from video file
3. **SpeechToTextEngine** converts audio to timestamped transcript
4. **TranscriptSegmenter** creates 20-60 second candidate windows with sliding window approach
5. **ViralityScoringEngine** scores each segment using LLM-based analysis
6. **SegmentRanker** sorts segments by score and selects top 5
7. **PlatformOptimizationEngine** generates platform-specific metadata for the top segment
8. **OutputFormatter** structures results for presentation

### Technology Choices

- **Speech-to-Text**: OpenAI Whisper API (accurate, supports timestamps, handles various audio qualities)
- **LLM for Scoring**: GPT-4 or similar (strong at analyzing emotional intensity, narrative structure, and hook strength)
- **LLM for Optimization**: GPT-4 or similar (excellent at platform-specific copywriting and tone adaptation)
- **Audio Extraction**: FFmpeg (industry standard, reliable, supports all major video formats)

## Components and Interfaces

### 1. VideoInputValidator

**Responsibility**: Validate video file and duration constraints

**Interface**:
```
function validateVideo(videoFile: File) -> Result<VideoDuration, ValidationError>
  Input: videoFile (File object or path)
  Output: Success with duration in seconds, or Error with reason
  
  Validates:
  - File exists and is readable
  - Duration >= 30 minutes (1800 seconds)
  - Duration <= 3 hours (10800 seconds)
```

**Implementation Notes**:
- Use FFprobe (part of FFmpeg) to extract video duration without loading entire file
- Return specific error messages for each validation failure

### 2. AudioExtractor

**Responsibility**: Extract audio track from video file

**Interface**:
```
function extractAudio(videoFile: File) -> Result<AudioFile, ExtractionError>
  Input: videoFile (validated video file)
  Output: Success with audio file path, or Error with reason
  
  Extracts:
  - Audio track in WAV or MP3 format
  - Maintains original audio quality
```

**Implementation Notes**:
- Use FFmpeg command: `ffmpeg -i input.mp4 -vn -acodec pcm_s16le -ar 16000 output.wav`
- 16kHz sample rate is optimal for Whisper API
- Store temporary audio files with unique identifiers

### 3. SpeechToTextEngine

**Responsibility**: Convert audio to timestamped transcript

**Interface**:
```
function transcribe(audioFile: AudioFile) -> Result<Transcript, TranscriptionError>
  Input: audioFile (audio file path)
  Output: Success with Transcript object, or Error with reason
  
  Transcript structure:
  - segments: Array of {text: string, start: float, end: float}
  - language: detected language code
  - duration: total audio duration
```

**Implementation Notes**:
- Use OpenAI Whisper API with `timestamp_granularities=["segment"]`
- Handle API rate limits and retries
- Whisper returns segments with word-level or segment-level timestamps
- Cache transcripts to avoid re-processing same video

### 4. TranscriptSegmenter

**Responsibility**: Create candidate windows from transcript

**Interface**:
```
function segmentTranscript(transcript: Transcript) -> Array<CandidateWindow>
  Input: transcript (Transcript object with timestamps)
  Output: Array of CandidateWindow objects
  
  CandidateWindow structure:
  - text: string (transcript text for this window)
  - startTime: float (seconds)
  - endTime: float (seconds)
  - duration: float (seconds, typically 20-60)
```

**Implementation Notes**:
- Use sliding window approach with 10-second step size
- Window sizes: 20s, 30s, 40s, 50s, 60s (generate multiple window sizes)
- Ensure windows align with natural speech boundaries (don't cut mid-sentence)
- Use Whisper's segment boundaries as natural break points

**Sliding Window Algorithm**:
```
For each window_size in [20, 30, 40, 50, 60]:
  For start_time from 0 to (duration - window_size) step 10:
    end_time = start_time + window_size
    Extract transcript text from start_time to end_time
    Create CandidateWindow(text, start_time, end_time, window_size)
```

### 5. ViralityScoringEngine

**Responsibility**: Score each candidate window for virality potential

**Interface**:
```
function scoreSegment(window: CandidateWindow) -> ScoredSegment
  Input: window (CandidateWindow object)
  Output: ScoredSegment with scores and reasoning
  
  ScoredSegment structure:
  - window: CandidateWindow (original window)
  - emotionalIntensity: float (0-20)
  - storyPeak: float (0-20)
  - hookStrength: float (0-25)
  - boldStatements: float (0-20)
  - topicRelevance: float (0-15)
  - viralityScore: float (0-100, sum of above)
  - reasoning: string (explanation of score)
```

**Implementation Notes**:
- Use LLM with structured prompt to analyze each factor
- Prompt engineering is critical for consistent scoring

**Scoring Prompt Template**:
```
Analyze the following video transcript segment for virality potential.

Segment (duration: {duration}s):
"{text}"

Score the segment on these factors (provide scores and brief reasoning):

1. Emotional Intensity (0-20): Strong claims, excitement, controversial phrasing
2. Story Peak (0-20): Revelation moments, narrative climax, surprising turns
3. Hook Strength (0-25): First 3-5 seconds' ability to capture attention
4. Bold Statements (0-20): Surprising insights, contrarian views, memorable quotes
5. Topic Relevance (0-15): Clarity and appeal of the topic

Return JSON:
{
  "emotionalIntensity": <score>,
  "storyPeak": <score>,
  "hookStrength": <score>,
  "boldStatements": <score>,
  "topicRelevance": <score>,
  "reasoning": "<brief explanation>"
}
```

**Scoring Formula**:
```
viralityScore = emotionalIntensity + storyPeak + hookStrength + boldStatements + topicRelevance
Range: 0-100
```

### 6. SegmentRanker

**Responsibility**: Rank segments and select top 5

**Interface**:
```
function rankSegments(segments: Array<ScoredSegment>) -> Array<ScoredSegment>
  Input: segments (array of scored segments)
  Output: Array of top 5 segments, sorted by viralityScore descending
  
  Ranking rules:
  - Primary sort: viralityScore (descending)
  - Secondary sort: startTime (ascending) for tie-breaking
  - Return top 5 only
```

**Implementation Notes**:
- Simple sort operation
- If fewer than 5 segments, return all available
- Maintain stable sort for reproducibility

### 7. PlatformOptimizationEngine

**Responsibility**: Generate platform-specific metadata for top segment

**Interface**:
```
function optimizeForPlatforms(segment: ScoredSegment) -> PlatformMetadata
  Input: segment (top-ranked ScoredSegment)
  Output: PlatformMetadata with YouTube, Instagram, TikTok optimizations
  
  PlatformMetadata structure:
  - youtubeShorts: YouTubeShortsMetadata
  - instagramReels: InstagramReelsMetadata
  - tiktok: TikTokMetadata
```

**Sub-Interfaces**:

```
YouTubeShortsMetadata:
  - title: string (curiosity + SEO optimized)
  - description: string (formatted for search indexing)
  - hookSuggestion: string (first 3 seconds)
  - pinnedComment: string
  - hashtags: Array<string>

InstagramReelsMetadata:
  - caption: string (engagement + relatability)
  - firstLine: string (scroll-stopper)
  - callToAction: string (encourage saves/shares)
  - hashtags: Array<string> (5-8 tags)
  - emojiSuggestions: Array<string>

TikTokMetadata:
  - hookLine: string (highly punchy)
  - caption: string (short, max impact)
  - hashtags: Array<string> (niche + broad mix)
  - textOverlaySuggestion: string (optional)
```

**Implementation Notes**:
- Use separate LLM prompts for each platform to ensure distinct styles
- Prompts should include platform-specific guidelines and examples

**YouTube Shorts Prompt Template**:
```
Create YouTube Shorts metadata for this viral clip:

Transcript: "{text}"
Virality factors: {reasoning}

Generate:
1. Title: Curiosity-driven, SEO-optimized (max 100 chars)
2. Description: Search-friendly, can be longer, include context
3. Hook suggestion: First 3 seconds to capture attention
4. Pinned comment: Engage viewers, ask question or add context
5. Hashtags: 5-8 tags optimized for YouTube Shorts discovery

Style: SEO-aware, curiosity-driven, informative

Return JSON with fields: title, description, hookSuggestion, pinnedComment, hashtags
```

**Instagram Reels Prompt Template**:
```
Create Instagram Reels metadata for this viral clip:

Transcript: "{text}"
Virality factors: {reasoning}

Generate:
1. Caption: Relatable, emotional, storytelling tone (max 2200 chars)
2. First line: Must be a scroll-stopper (show in preview)
3. Call-to-action: Encourage saves/shares
4. Hashtags: 5-8 relevant tags
5. Emoji suggestions: Appropriate but not excessive

Style: Relatable, emotional, community-oriented, natural

Return JSON with fields: caption, firstLine, callToAction, hashtags, emojiSuggestions
```

**TikTok Prompt Template**:
```
Create TikTok metadata for this viral clip:

Transcript: "{text}"
Virality factors: {reasoning}

Generate:
1. Hook line: Highly punchy, immediate attention grab
2. Caption: Short, maximum impact (max 150 chars)
3. Hashtags: Mix of niche and broad (5-8 tags)
4. Text overlay suggestion: Optional on-screen text

Style: Bold, fast, high-energy, slightly informal, trend-aligned

Return JSON with fields: hookLine, caption, hashtags, textOverlaySuggestion
```

### 8. OutputFormatter

**Responsibility**: Structure final output for presentation

**Interface**:
```
function formatOutput(topSegments: Array<ScoredSegment>, platformMetadata: PlatformMetadata) -> FormattedOutput
  Input: 
    - topSegments (top 5 ranked segments)
    - platformMetadata (optimizations for #1 segment)
  Output: FormattedOutput (structured presentation)
  
  FormattedOutput structure:
  - topSegments: Array of segment summaries
  - bestSegment: Detailed info for #1 segment
  - platformOptimizations: Platform-specific metadata
```

**Implementation Notes**:
- Format timestamps as MM:SS or HH:MM:SS
- Present virality scores with 1 decimal place
- Group platform metadata clearly with headers

## Data Models

### Core Data Structures

```
VideoDuration:
  - seconds: float
  - formatted: string (e.g., "1:45:30")

AudioFile:
  - path: string
  - format: string (e.g., "wav", "mp3")
  - sampleRate: int (e.g., 16000)

Transcript:
  - segments: Array<TranscriptSegment>
  - language: string
  - duration: float

TranscriptSegment:
  - text: string
  - start: float (seconds)
  - end: float (seconds)

CandidateWindow:
  - text: string
  - startTime: float
  - endTime: float
  - duration: float

ScoredSegment:
  - window: CandidateWindow
  - emotionalIntensity: float (0-20)
  - storyPeak: float (0-20)
  - hookStrength: float (0-25)
  - boldStatements: float (0-20)
  - topicRelevance: float (0-15)
  - viralityScore: float (0-100)
  - reasoning: string

YouTubeShortsMetadata:
  - title: string
  - description: string
  - hookSuggestion: string
  - pinnedComment: string
  - hashtags: Array<string>

InstagramReelsMetadata:
  - caption: string
  - firstLine: string
  - callToAction: string
  - hashtags: Array<string>
  - emojiSuggestions: Array<string>

TikTokMetadata:
  - hookLine: string
  - caption: string
  - hashtags: Array<string>
  - textOverlaySuggestion: string

PlatformMetadata:
  - youtubeShorts: YouTubeShortsMetadata
  - instagramReels: InstagramReelsMetadata
  - tiktok: TikTokMetadata

FormattedOutput:
  - topSegments: Array<SegmentSummary>
  - bestSegment: ScoredSegment
  - platformOptimizations: PlatformMetadata

SegmentSummary:
  - rank: int
  - startTime: string (formatted)
  - endTime: string (formatted)
  - viralityScore: float
  - reasoning: string

ValidationError:
  - code: string (e.g., "DURATION_TOO_SHORT")
  - message: string

ExtractionError:
  - code: string (e.g., "AUDIO_EXTRACTION_FAILED")
  - message: string

TranscriptionError:
  - code: string (e.g., "API_ERROR")
  - message: string
```

### Data Flow

1. **Input**: Video file → VideoDuration
2. **Extraction**: Video file → AudioFile
3. **Transcription**: AudioFile → Transcript
4. **Segmentation**: Transcript → Array<CandidateWindow>
5. **Scoring**: CandidateWindow → ScoredSegment
6. **Ranking**: Array<ScoredSegment> → Array<ScoredSegment> (top 5)
7. **Optimization**: ScoredSegment → PlatformMetadata
8. **Formatting**: (Array<ScoredSegment>, PlatformMetadata) → FormattedOutput


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Input Validation Properties

**Property 1: Valid duration acceptance**
*For any* video with duration between 30 minutes (1800 seconds) and 3 hours (10800 seconds) inclusive, the validation function should accept the video and return success.
**Validates: Requirements 1.1**

**Property 2: Short video rejection**
*For any* video with duration less than 30 minutes (1800 seconds), the validation function should reject the video and return a descriptive error message.
**Validates: Requirements 1.2**

**Property 3: Long video rejection**
*For any* video with duration greater than 3 hours (10800 seconds), the validation function should reject the video and return a descriptive error message.
**Validates: Requirements 1.3**

**Property 4: Audio extraction trigger**
*For any* valid video (duration within 30 min - 3 hours), accepting the video should trigger audio extraction.
**Validates: Requirements 1.4**

### Transcript Processing Properties

**Property 5: Transcript structure completeness**
*For any* audio file, the transcription function should return a transcript object containing segments with text, start timestamps, and end timestamps.
**Validates: Requirements 2.1**

**Property 6: Candidate window duration bounds**
*For any* transcript, all generated candidate windows should have durations between 20 and 60 seconds inclusive.
**Validates: Requirements 2.2**

**Property 7: Timestamp preservation**
*For any* transcript with timestamps, all candidate windows generated from it should have start and end times that fall within the original transcript's time range.
**Validates: Requirements 2.3**

### Scoring Properties

**Property 8: Scoring completeness**
*For any* candidate window, the scoring function should return a scored segment with all five scoring components (emotionalIntensity, storyPeak, hookStrength, boldStatements, topicRelevance), each within their specified ranges (0-20, 0-20, 0-25, 0-20, 0-15 respectively).
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

**Property 9: Virality score bounds**
*For any* candidate window, the computed virality score should be between 0 and 100 inclusive, and should equal the sum of the five scoring components.
**Validates: Requirements 3.6**

**Property 10: Segment ranking order**
*For any* collection of scored segments, after ranking, each segment should have a virality score greater than or equal to the next segment's score (descending order).
**Validates: Requirements 3.7**

### Selection Properties

**Property 11: Top 5 selection**
*For any* collection of 5 or more scored segments, the selection function should return exactly 5 segments.
**Validates: Requirements 4.1**

**Property 12: Segment presentation completeness**
*For any* selected segment in the output, the formatted representation should contain startTime, endTime, viralityScore, and reasoning fields.
**Validates: Requirements 4.2**

**Property 13: Tie-breaking consistency**
*For any* collection of segments where multiple segments have identical virality scores, those segments should be ordered by their start timestamp in ascending order.
**Validates: Requirements 4.3**

### Platform Optimization Properties

**Property 14: YouTube Shorts metadata completeness**
*For any* scored segment, the YouTube Shorts optimization should produce metadata containing all required fields: title, description, hookSuggestion, pinnedComment, and hashtags (non-empty array).
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

**Property 15: Instagram Reels metadata completeness**
*For any* scored segment, the Instagram Reels optimization should produce metadata containing all required fields: caption, firstLine, callToAction, emojiSuggestions, and hashtags (array with 5-8 elements).
**Validates: Requirements 6.1, 6.2, 6.4, 6.5, 6.6**

**Property 16: TikTok metadata completeness**
*For any* scored segment, the TikTok optimization should produce metadata containing all required fields: hookLine, caption, hashtags (non-empty array), and textOverlaySuggestion.
**Validates: Requirements 7.1, 7.2, 7.4, 7.5**

### Output Format Properties

**Property 17: Complete output structure**
*For any* set of top segments and platform metadata, the formatted output should contain three distinct platform sections (youtubeShorts, instagramReels, tiktok), each with all their required metadata fields, and a topSegments array with all required segment information.
**Validates: Requirements 8.1, 8.2, 8.3**

**Property 18: Reasoning presence**
*For any* scored segment in the output, the segment should include a non-empty reasoning field explaining the virality score.
**Validates: Requirements 8.4**

### Error Handling Properties

**Property 19: Validation error descriptiveness**
*For any* invalid video input (wrong duration, missing file, etc.), the validation error should contain both an error code and a descriptive message indicating the specific failure.
**Validates: Requirements 9.1**

**Property 20: Scoring error recovery**
*For any* collection of candidate windows where scoring fails for some windows, the system should continue processing the remaining windows and return results for successfully scored segments.
**Validates: Requirements 9.4**

**Property 21: Platform optimization error recovery**
*For any* platform optimization failure, the system should return partial results with successful platform metadata and error indicators for failed platforms.
**Validates: Requirements 9.5**

## Error Handling

### Error Categories

**1. Input Validation Errors**
- **DURATION_TOO_SHORT**: Video duration < 30 minutes
- **DURATION_TOO_LONG**: Video duration > 3 hours
- **FILE_NOT_FOUND**: Video file does not exist
- **FILE_NOT_READABLE**: Video file cannot be read
- **INVALID_FORMAT**: Video format not supported

**2. Processing Errors**
- **AUDIO_EXTRACTION_FAILED**: FFmpeg failed to extract audio
- **TRANSCRIPTION_FAILED**: Whisper API returned error
- **TRANSCRIPTION_TIMEOUT**: Whisper API timed out
- **NO_VIABLE_WINDOWS**: Transcript too short to generate candidate windows
- **SCORING_FAILED**: LLM scoring returned invalid response

**3. Optimization Errors**
- **YOUTUBE_OPTIMIZATION_FAILED**: YouTube metadata generation failed
- **INSTAGRAM_OPTIMIZATION_FAILED**: Instagram metadata generation failed
- **TIKTOK_OPTIMIZATION_FAILED**: TikTok metadata generation failed

### Error Handling Strategies

**Fail Fast (Stop Processing)**:
- Input validation errors → Return error immediately, do not proceed
- Audio extraction errors → Return error, cannot continue without audio
- Transcription errors → Return error, cannot continue without transcript
- No viable windows → Return error, insufficient content

**Graceful Degradation (Continue Processing)**:
- Individual segment scoring errors → Log error, skip segment, continue with others
- Platform optimization errors → Return partial results with error indicators

**Retry Logic**:
- Whisper API errors → Retry up to 3 times with exponential backoff
- LLM API errors → Retry up to 3 times with exponential backoff

**Error Response Format**:
```
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description",
    "details": {} // Optional additional context
  }
}
```

**Partial Success Format**:
```
{
  "success": true,
  "data": {
    "topSegments": [...],
    "platformOptimizations": {
      "youtubeShorts": {...},
      "instagramReels": null,
      "tiktok": {...}
    }
  },
  "warnings": [
    {
      "code": "INSTAGRAM_OPTIMIZATION_FAILED",
      "message": "Failed to generate Instagram Reels metadata"
    }
  ]
}
```

## Testing Strategy

### Dual Testing Approach

The system will use both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Specific video duration edge cases (exactly 30 min, exactly 3 hours)
- Empty transcript handling
- Malformed API responses
- Specific platform metadata format validation
- Integration between components

**Property-Based Tests**: Verify universal properties across all inputs
- Random video durations to test validation boundaries
- Random transcript structures to test segmentation
- Random candidate windows to test scoring completeness
- Random scored segments to test ranking consistency
- Random platform metadata to test field completeness

### Property-Based Testing Configuration

**Testing Library**: Use a property-based testing library appropriate for the implementation language:
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Java: jqwik
- Go: gopter

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: **Feature: viral-clip-optimizer, Property {number}: {property_text}**

**Example Property Test Structure** (Python with Hypothesis):
```python
from hypothesis import given, strategies as st

@given(st.floats(min_value=1800, max_value=10800))
def test_valid_duration_acceptance(duration_seconds):
    """
    Feature: viral-clip-optimizer, Property 1: Valid duration acceptance
    For any video with duration between 30 minutes and 3 hours inclusive,
    the validation function should accept the video and return success.
    """
    result = validateVideo(create_mock_video(duration_seconds))
    assert result.is_success()
    assert result.value.seconds == duration_seconds
```

### Testing Coverage

**Component-Level Tests**:
1. **VideoInputValidator**: Unit tests for edge cases, property tests for duration ranges
2. **AudioExtractor**: Unit tests for format handling, integration tests with FFmpeg
3. **SpeechToTextEngine**: Unit tests with mocked API, integration tests with real API
4. **TranscriptSegmenter**: Property tests for window bounds, unit tests for boundary alignment
5. **ViralityScoringEngine**: Property tests for score ranges, unit tests for specific scoring scenarios
6. **SegmentRanker**: Property tests for sort order, unit tests for tie-breaking
7. **PlatformOptimizationEngine**: Property tests for metadata completeness, unit tests for platform-specific formatting
8. **OutputFormatter**: Property tests for structure completeness, unit tests for formatting

**Integration Tests**:
- End-to-end pipeline with sample videos
- Error propagation through pipeline
- Partial failure scenarios

**Performance Tests** (not property-based):
- Processing time for 30-minute video
- Processing time for 3-hour video
- Memory usage during processing
- API rate limit handling

### Test Data Generation

**For Property Tests**:
- Generate random video durations across valid and invalid ranges
- Generate random transcripts with varying lengths and segment counts
- Generate random candidate windows with varying content
- Generate random scored segments with varying scores
- Generate random platform metadata structures

**For Unit Tests**:
- Curated examples of high-virality content
- Edge cases (empty transcripts, single-word segments, etc.)
- Known failure scenarios
- Specific platform metadata examples

### Continuous Validation

- Run property tests on every commit (100 iterations minimum)
- Run full property test suite nightly (1000 iterations per property)
- Monitor for flaky tests and investigate root causes
- Track property test failures to identify edge cases not covered by unit tests
