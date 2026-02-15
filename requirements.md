# Requirements Document

## Introduction

The Viral Clip Optimizer is a system designed to automatically identify high-virality short-form clips within long-form video content (30 minutes to 3 hours) and generate platform-specific optimized metadata for YouTube Shorts, Instagram Reels, and TikTok. The system addresses the time-intensive manual process of finding viral moments and the lack of data-driven, platform-specific optimization that content creators currently face.

## Glossary

- **System**: The Viral Clip Optimizer application
- **Long_Form_Video**: Video content ranging from 30 minutes to 3 hours in duration
- **Viral_Segment**: A 20-60 second clip extracted from a Long_Form_Video with high virality potential
- **Virality_Score**: A numerical score (0-100) representing the predicted viral potential of a segment
- **Transcript**: Text representation of spoken audio from a video
- **Candidate_Window**: A 20-60 second segment of transcript being evaluated for virality
- **Hook**: The first 3-5 seconds of content designed to capture viewer attention
- **Speech_To_Text_Engine**: The component that converts audio to text (e.g., Whisper)
- **Scoring_Engine**: The component that calculates virality scores based on multiple factors
- **Optimization_Engine**: The component that generates platform-specific metadata
- **Emotional_Intensity**: Measure of strong claims, excitement, or controversial phrasing in content
- **Story_Peak**: A moment of revelation, climax, or significant narrative development
- **Platform_Metadata**: Platform-specific titles, captions, hashtags, and formatting

## Requirements

### Requirement 1: Video Input Processing

**User Story:** As a content creator, I want to submit long-form videos for analysis, so that the system can identify viral clip opportunities.

#### Acceptance Criteria

1. WHEN a Long_Form_Video between 30 minutes and 3 hours is provided, THE System SHALL accept the video for processing
2. WHEN a video shorter than 30 minutes is provided, THE System SHALL reject the input and return an error message
3. WHEN a video longer than 3 hours is provided, THE System SHALL reject the input and return an error message
4. WHEN a video is accepted, THE System SHALL extract the audio track for transcript generation

### Requirement 2: Transcript Generation

**User Story:** As a content creator, I want the system to generate accurate transcripts from my videos, so that text-based analysis can be performed.

#### Acceptance Criteria

1. WHEN audio is extracted from a Long_Form_Video, THE Speech_To_Text_Engine SHALL generate a complete transcript with timestamps
2. WHEN transcript generation completes, THE System SHALL segment the transcript into Candidate_Windows of 20-60 seconds
3. WHEN segmenting transcripts, THE System SHALL preserve timestamp information for each Candidate_Window
4. WHEN transcript generation fails, THE System SHALL return a descriptive error message

### Requirement 3: Viral Segment Scoring

**User Story:** As a content creator, I want the system to score segments based on virality potential, so that I can focus on the most promising clips.

#### Acceptance Criteria

1. WHEN analyzing a Candidate_Window, THE Scoring_Engine SHALL evaluate Emotional_Intensity based on strong claims, excitement, and controversial phrasing
2. WHEN analyzing a Candidate_Window, THE Scoring_Engine SHALL identify Story_Peak moments including revelations and narrative climaxes
3. WHEN analyzing a Candidate_Window, THE Scoring_Engine SHALL evaluate Hook strength in the first 3-5 seconds
4. WHEN analyzing a Candidate_Window, THE Scoring_Engine SHALL identify bold statements and surprising insights
5. WHEN analyzing a Candidate_Window, THE Scoring_Engine SHALL evaluate topic relevance strength
6. WHEN all factors are evaluated, THE Scoring_Engine SHALL compute a Virality_Score between 0 and 100
7. WHEN scoring is complete, THE System SHALL rank all Candidate_Windows by Virality_Score in descending order

### Requirement 4: Top Segment Selection

**User Story:** As a content creator, I want to see the top 5 viral segment candidates, so that I can review the best opportunities.

#### Acceptance Criteria

1. WHEN all segments are scored and ranked, THE System SHALL select the top 5 Viral_Segments
2. WHEN presenting results, THE System SHALL display start timestamp, end timestamp, Virality_Score, and reasoning for each of the top 5 segments
3. WHEN multiple segments have identical scores, THE System SHALL maintain consistent ordering based on timestamp
4. WHEN fewer than 5 segments are available, THE System SHALL return all available segments

### Requirement 5: YouTube Shorts Optimization

**User Story:** As a content creator, I want YouTube Shorts-optimized metadata for my top viral segment, so that I can maximize discoverability on YouTube.

#### Acceptance Criteria

1. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL create a title optimized for curiosity and SEO
2. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL create a description formatted for YouTube search indexing
3. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL provide a Hook suggestion for the first 3 seconds
4. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL suggest a pinned comment
5. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL provide hashtags optimized for YouTube Shorts discovery
6. WHEN generating YouTube Shorts metadata, THE Optimization_Engine SHALL use an SEO-aware, curiosity-driven style with longer descriptions allowed

### Requirement 6: Instagram Reels Optimization

**User Story:** As a content creator, I want Instagram Reels-optimized metadata for my top viral segment, so that I can maximize engagement on Instagram.

#### Acceptance Criteria

1. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL create a caption styled for engagement and relatability
2. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL ensure the first line acts as a scroll-stopper
3. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL use a natural storytelling tone
4. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL include emojis that are appropriate but not excessive
5. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL provide 5-8 relevant hashtags
6. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL include a call-to-action encouraging saves and shares
7. WHEN generating Instagram Reels metadata, THE Optimization_Engine SHALL use a relatable, emotional, community-oriented style

### Requirement 7: TikTok Optimization

**User Story:** As a content creator, I want TikTok-optimized metadata for my top viral segment, so that I can maximize reach on TikTok.

#### Acceptance Criteria

1. WHEN generating TikTok metadata, THE Optimization_Engine SHALL create a highly punchy hook line
2. WHEN generating TikTok metadata, THE Optimization_Engine SHALL create a short caption with maximum impact
3. WHEN generating TikTok metadata, THE Optimization_Engine SHALL use a trend-aligned tone
4. WHEN generating TikTok metadata, THE Optimization_Engine SHALL provide a hashtag mix of niche and broad tags
5. WHEN generating TikTok metadata, THE Optimization_Engine SHALL optionally suggest text overlay content
6. WHEN generating TikTok metadata, THE Optimization_Engine SHALL use a bold, fast, high-energy, slightly informal style

### Requirement 8: Output Format and Presentation

**User Story:** As a content creator, I want clearly structured output, so that I can quickly understand and use the results.

#### Acceptance Criteria

1. WHEN presenting results, THE System SHALL display the top 5 Viral_Segments with all required information in a structured format
2. WHEN presenting platform-specific optimizations, THE System SHALL clearly separate YouTube Shorts, Instagram Reels, and TikTok sections
3. WHEN presenting platform-specific optimizations, THE System SHALL include all required metadata fields for each platform
4. WHEN presenting Virality_Score, THE System SHALL include an explanation of why the segment scored highly

### Requirement 9: Error Handling and Validation

**User Story:** As a content creator, I want clear error messages when something goes wrong, so that I can understand and resolve issues.

#### Acceptance Criteria

1. WHEN video input validation fails, THE System SHALL return a descriptive error message indicating the specific validation failure
2. WHEN transcript generation fails, THE System SHALL return a descriptive error message and halt processing
3. WHEN no viable Candidate_Windows are found, THE System SHALL return a message indicating insufficient content for analysis
4. IF an error occurs during scoring, THEN THE System SHALL log the error and continue processing remaining segments
5. IF an error occurs during platform optimization, THEN THE System SHALL return partial results with an error indication for the failed platform
