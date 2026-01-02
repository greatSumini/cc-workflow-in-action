# YouTube Content Collection Summary - 커서맛피아

**Collection Date:** 2026-01-02  
**Channel:** 커서맛피아 (Cursor맛피아)  
**Channel ID:** UC6xro-nRXlpa4A5UoeFKUDA  
**Channel URL:** https://www.youtube.com/@커서맛피아

---

## Collection Statistics

### Videos Collected
- **Total Videos:** 10
- **Collection Method:** YouTube Data API v3
- **API Key Used:** Yes

### Transcript Collection
- **Total Videos with Transcripts:** 9 (90% success rate)
- **Failed Transcript Collection:** 1
- **Transcript Method:** youtube-transcript-api
- **Transcript Language:** Korean (ko)
- **Transcript Type:** Auto-generated
- **Total Transcript Characters:** 253,540 characters

---

## Collected Videos

### 1. ✅ vibe-coding-saas-development.md (174KB)
- **Video ID:** oJv7YoSDy4k
- **Title:** 바이브 코딩으로 SaaS 만들기
- **Transcript:** ✅ 75,971 characters (5,507 entries)
- **Published:** 2025-11-15
- **Views:** 4,488

### 2. ✅ how-i-claude-code-ai-agent-optimization.md (113KB)
- **Video ID:** wDP91skrk5M
- **Title:** 이렇게 Claude Code 씁니다 (AI Agent 최적화)
- **Transcript:** ✅ 48,589 characters (3,184 entries)
- **Published:** 2025-12-27
- **Views:** 1,223

### 3. ✅ interactive-web-clone-coding-1.md (101KB)
- **Video ID:** b1yURKEWG4E
- **Title:** 인터랙티브 웹 클론 코딩 1편
- **Transcript:** ✅ 42,894 characters (3,098 entries)
- **Published:** 2025-11-28
- **Views:** 2,178

### 4. ✅ saas-launch-in-30-minutes.md (97KB)
- **Video ID:** ZWAsMQE6RJY
- **Title:** 30분만에 SaaS 런칭하기
- **Transcript:** ✅ 41,332 characters (2,626 entries)
- **Published:** 2025-10-10
- **Views:** 4,654

### 5. ✅ merry-christmas-with-claude-code.md (69KB)
- **Video ID:** EJktHGJiVcE
- **Title:** Merry Christmas (feat. Claude Code)
- **Transcript:** ✅ 29,402 characters (2,130 entries)
- **Published:** 2025-12-25
- **Views:** 658

### 6. ✅ backend-mcp-development-tutorial.md (15KB)
- **Video ID:** 0ID44TZTIGI
- **Title:** 백엔드 개발자의 MCP 개발 튜토리얼
- **Transcript:** ✅ 5,995 characters (440 entries)
- **Published:** 2025-12-15
- **Views:** 1,293

### 7. ✅ vibe-coding-qa-session-1.md (12KB)
- **Video ID:** JMEFRM7a_sg
- **Title:** 바이브 코딩 Q&A 1편
- **Transcript:** ✅ 4,513 characters (236 entries)
- **Published:** 2025-10-05
- **Views:** 2,087

### 8. ✅ prompt-techniques-for-developers.md (6.9KB)
- **Video ID:** OLGG_URLSjI
- **Title:** 개발자를 위한 프롬프트 테크닉
- **Transcript:** ✅ 2,463 characters (128 entries)
- **Published:** 2025-08-22
- **Views:** 3,286

### 9. ✅ managing-multiple-vibe-coding-tools.md (6.3KB)
- **Video ID:** wKwr2nYavH8
- **Title:** 여러 바이브 코딩 도구 관리 방법
- **Transcript:** ✅ 2,381 characters (125 entries)
- **Published:** 2025-09-26
- **Views:** 2,516

### 10. ❌ claude-code-agent-tutorial.md (556B)
- **Video ID:** 4huGq84wLdY
- **Title:** Claude Code로 Agent 만드는 법
- **Transcript:** ❌ Transcripts disabled (Live stream)
- **Published:** 2026-01-02
- **Views:** 329
- **Duration:** Live

---

## File Structure

All files are saved in:
```
/Users/choesumin/Desktop/cc-system-main/content/raw/2026-01-02-커서맛피아/
```

### Markdown File Format

Each video file contains:
- **Frontmatter** with metadata (videoId, title, channel, URL, stats, transcript info)
- **Description** section
- **Key Topics** section
- **Transcript** section (for successful collections)

### Frontmatter Fields

```yaml
---
videoId: "VIDEO_ID"
title: "Video Title"
channel: "Channel Name"
channelId: "CHANNEL_ID"
url: https://www.youtube.com/watch?v=VIDEO_ID
publishedAt: ISO_DATE
collectedAt: ISO_DATE
viewCount: NUMBER
likeCount: NUMBER
commentCount: NUMBER
duration: "DURATION"
source: api
hasTranscript: true/false
transcriptLanguage: ko
transcriptGenerated: true/false
transcriptEntries: NUMBER
---
```

---

## Next Steps

1. **Extract Insights** - Analyze video content and transcripts
2. **Generate Outlines** - Create blog post outlines
3. **Write Blog Posts** - Generate full blog articles

---

## Technical Details

### API Configuration
- **YouTube Data API v3:** Used for video metadata
- **API Key:** Configured in `/Users/choesumin/Desktop/cc-system-main/content/config.json`
- **Transcript API:** youtube-transcript-api (Python library)

### Collection Process
1. Read channel configuration from `channels.json`
2. Fetch video list using YouTube Data API v3
3. Extract video metadata (title, description, stats)
4. Fetch Korean auto-generated transcripts
5. Save to markdown files with frontmatter
6. Update workflow state

### Transcript Fallback Strategy
1. Try manually created Korean transcript
2. Try auto-generated Korean transcript
3. Try any Korean transcript
4. Try manually created English transcript
5. Try auto-generated English transcript
6. Try any English transcript
7. Mark as failed if none available

---

**Generated:** 2026-01-02T10:00:00Z  
**Total File Size:** ~594 KB (10 markdown files)
