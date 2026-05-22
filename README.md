# Privox

**Privacy-Aware Text Reader, Analyzer & Natural Voice Speaker**

Privox is a lightweight web app that lets you safely process English text: it automatically scans for personally identifiable information (PII), redacts sensitive data if needed, extracts sentiment (positive/negative/neutral with confidence scores) and key phrases, then converts the (optionally redacted) text into natural-sounding speech using customizable male or female voices — all played directly in your browser.

### Key Features
- 🔒 **PII Detection & Redaction** — Uses AWS Comprehend to identify and mask names, emails, phones, addresses, etc., with alerts and redacted preview
- 📊 **Sentiment & Keyword Analysis** — Get emotional tone insights + top keywords/phrases via AWS Comprehend
- 🗣️ **Natural Text-to-Speech** — Powered by AWS Polly neural voices (multiple male/female options in US/UK accents)
- 🎨 **Clean, Modern UI** — Light blue theme, responsive single-page experience with inline audio player
- 🔐 **Privacy-Focused** — No audio input, no file uploads — pure client-entered text; processing emphasizes data protection

### Tech Stack
- **Frontend**: HTML, CSS (light blue theme), JavaScript  
- **Backend**: Python + Flask  
- **AI Services**: AWS Comprehend (PII, sentiment, keywords) + AWS Polly (TTS)  
- **AWS SDK**: boto3  
- **Deployment**: AWS Elastic Beanstalk / Lambda + API Gateway  
- **Audio Playback**: HTML5 `<audio>` (direct MP3 stream from Polly)### Why Privox?
Perfect for:
- Reading personal notes/journals aloud without leaking sensitive info
- Analyzing tone before sending emails/messages
- Accessibility needs with mood-aware read-aloud
- Quick privacy-safe text processing demos

### Getting Started
1. Clone the repo: `git clone https://github.com/YOUR-USERNAME/privox.git`
2. Set up AWS credentials (IAM role/user with Comprehend & Polly permissions)
3. Install dependencies (if using Node.js backend) or open `index.html` for static prototype
4. Run locally or deploy to AWS

(Full setup instructions coming soon — currently in active development!)

Built by ISHA and Ruchi as a student/project showcase. Feedback welcome! 🚀
