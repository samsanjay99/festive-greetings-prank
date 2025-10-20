# Happy Diwali Website

## Overview
A festive Diwali greeting website that allows users to receive personalized Diwali blessings. The site features beautiful animations with floating diyas (oil lamps), sparkles, fireworks, and rangoli patterns to celebrate the Festival of Lights.

## Purpose
- Provide a fun, interactive Diwali greeting experience
- Display personalized messages based on user input
- Features special animations and effects for the festive occasion
- Includes a special prank feature for a specific user ("Manohar")

## Project Structure
```
.
├── index.html        # Landing page with name input form
├── festive.html      # Greeting page with personalized message and animations
├── celebrate.mp4     # Video file used for the special prank feature
├── .gitignore       # Git ignore file for Python and system files
└── replit.md        # This documentation file
```

## Technology Stack
- **Frontend**: Pure HTML, CSS, and JavaScript (no frameworks)
- **Server**: Python's built-in HTTP server
- **Styling**: Custom CSS with animations and gradients
- **Fonts**: Google Fonts (Poppins)

## Features
1. **Landing Page (index.html)**:
   - Name input form with elegant UI
   - Animated floating diyas and sparkles
   - Dynamic firework bursts with colorful particles
   - **Interactive click-to-burst**: Click anywhere on screen for spectacular firework explosion (60 particles)
   - Responsive design with glassmorphism effect
   - Gradient background with festival colors

2. **Greeting Page (festive.html)**:
   - Personalized Diwali message with the user's name
   - Multiple animated elements (enhanced fireworks, diyas, lamps, rangoli)
   - Spectacular particle-based firework animations in multiple colors
   - **Interactive click-to-burst**: Click anywhere on screen for extra-large firework explosion (80 particles)
   - Beautiful fade-in animations for text
   - Special prank mode for user "Manohar" (fullscreen video, disabled controls)

## How It Works
1. User enters their name on the landing page
2. Upon form submission, they are redirected to `festive.html?name=[username]`
3. The greeting page displays a personalized message
4. If the name is "Manohar", a special prank feature activates with video and restricted controls

## Development Setup
- **Server**: Python 3.11 HTTP server
- **Port**: 5000 (bound to 0.0.0.0)
- **Workflow**: Configured to automatically start the HTTP server

## Deployment
- **Target**: Autoscale (suitable for stateless websites)
- **Command**: `python -m http.server 5000 --bind 0.0.0.0`
- No build step required (pure static HTML)

## Recent Changes
- **2025-10-19**: 
  - Initial setup in Replit environment
  - Installed Python 3.11 module
  - Configured workflow for HTTP server on port 5000
  - Set up deployment configuration for autoscale
  - Added .gitignore for Python environment
  - Created project documentation
  - Enhanced both pages with dynamic firework animations
    - Added particle-based firework bursts with 30-40 particles per explosion
    - Implemented colorful firework effects (red, pink, gold, green, blue, magenta, white, orange)
    - Fireworks launch periodically at random positions
    - Smooth fade-out animations for realistic effect
  - Added interactive click-to-burst fireworks feature
    - Users can click anywhere on the screen to trigger large firework explosions
    - Click fireworks are bigger (60-80 particles) with larger spread and glow
    - Creates immersive, interactive celebration experience

## Notes
- This is a pure static website with no backend API or database
- All animations and interactions are handled via client-side JavaScript
- The prank feature is harmless and only prevents certain keyboard shortcuts and navigation for user "Manohar"
- Browser autoplay policies may prevent the video from playing automatically on some browsers
