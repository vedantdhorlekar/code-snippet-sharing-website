# Snippet Sharing App - Feature Implementation Roadmap

## Phase 1: Critical Fixes (COMPLETED)
- [x] Fix edit profile navigation
- [x] Fix profile update to save all fields
- [x] Fix fork snippet to show proper heading
- [x] Fix fork snippet to use files array

## Phase 2: Core Features (HIGH PRIORITY)
### 2.1 OAuth Authentication (Google Login)
- Add Google OAuth integration
- Update login/signup pages
- Store OAuth tokens securely

### 2.2 Embeddable Snippets (iframe)
- Generate iframe embed code
- Create embed preview page
- Add copy-to-clipboard functionality

### 2.3 Snippet Analytics Dashboard
- Views over time chart
- Unique views tracking
- Likes over time chart
- Top performing snippets

### 2.4 Smart Recommendations
- Collaborative filtering based on likes
- Content-based filtering by tags/language
- "Similar Snippets" section
- Personalized "For You" feed

## Phase 3: Advanced Features (MEDIUM PRIORITY)
### 3.1 AI-Powered Features
- Explain Code (using AI SDK)
- Auto-Tagging (analyze code and suggest tags)
- Code Conversion (translate between languages)

### 3.2 Live Code Execution (REPL)
- Frontend code execution (HTML/CSS/JS in iframe)
- Backend code execution (using Judge0 or Piston API)
- Console output display
- Input fields for dynamic testing

### 3.3 Code Linting & Formatting
- ESLint integration for error detection
- Prettier integration for code formatting
- "Format Code" button
- Linting suggestions

### 3.4 Tutorials
- Series of snippets with markdown
- Step-by-step guides
- Interactive documentation

## Phase 4: Social & Sharing (MEDIUM PRIORITY)
### 4.1 Social Media Sharing
- Twitter/X share button
- LinkedIn share button
- GitHub Gist export
- Copy share link

### 4.2 User Portfolio Pages
- Public profile customization
- Top snippets showcase
- Badges and achievements
- GitHub/LinkedIn links
- Export profile as resume

### 4.3 Activity Timeline & Heatmap
- Contribution heatmap (like GitHub)
- Timeline of snippets created
- Weekly activity graph
- Coding journey visualization

## Phase 5: Security & Account (LOW PRIORITY)
### 5.1 Password Reset
- Forgot password flow
- Email-based reset tokens
- Secure password update

### 5.2 Email Verification
- Verify email on signup
- Resend verification email

## Implementation Notes
- Use localStorage for client-side storage (current approach)
- Consider migrating to backend database for production
- Use AI SDK for AI features (Vercel AI Gateway)
- Use Judge0 or Piston API for code execution
- Implement proper error handling and validation
