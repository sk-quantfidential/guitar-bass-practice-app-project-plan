I want you to create a modern, professional Kotlin guitar and bass exercise Android application.

Before implementing any changes, please create a new feature branch following the naming convention 'feature/feature-name' for new features, 'fix/bug-description' for bug fixes, 'refactor/component-name' for refactoring and 'docs/update-readme' for documentation. 

Here's my vision:

APPLICATION OVERVIEW:
Create a native Android app in Kotlin designed for guitar, bass, and other stringed instrument practice. The app should focus on assisting users in creating, customizing, and practicing musical exercises with an emphasis on fretboard visualization, music theory, and AI-assisted exercise generation. The app should be modular, scalable, and responsive, with offline capabilities and support for multiple user profiles.

REPOSITORY STRUCTURE:
- The project-plan is located in the project-plan sub-directory.
- The protobuf definition is located in the protobuf-schemas sub-directory.
- The Kotlin application is located in the android-kotlin sub-directory.

CORE FEATURES:
- Exercise Library: Allow users to create, store, and modify musical exercises, each containing metadata such as instrument, difficulty, theory tags, and more.
- Fretboard Visualizer: Implement an interactive fretboard display with overlays for notes, keys, scales, arpeggios, and progress tracking. This should be rendered using Jetpack Compose and OpenGL/Skia for smooth graphics and responsiveness.
- Notation Renderer: Create a scrollable music notation display (including tab, stave, and chord chart), synced with exercise playback. Consider VexFlow for rendering the notation.
- Exercise Engine: Build the functionality for executing exercises with timing, note highlighting, and optional audio playback. Focus on a clean, intuitive user experience.
- AI Composer Agent: Integrate a cloud-based AI (e.g., OpenAI, Claude) via REST API that allows the app to generate musical exercises from natural language prompts. Implement natural language parsing to convert user inputs into structured exercises.
- User Profiles: Allow multiple user profiles, each with preferences for instrument selection and exercise customization.
- Customization Engine: Enable deep customization of exercises, including note ranges, keys, theory constraints, etc.
- Offline Mode: Ensure core features (exercise creation, storage, and playback) work offline, with cloud-based AI integration and sync restricted to online mode.
- Secure Storage: Use SQLCipher for encrypted local storage of exercises, user profiles, and settings.

USER INTERFACE & EXPERIENCE:
- Main Screen Layout:
    * Top Section: Display the fretboard with note overlays and progression highlights.
    * Bottom Section: Show a scrollable music notation (tab, stave, or chord chart).
- Design Requirements:
    * High-contrast, color-blind friendly UI with optional dark/light themes.
    * Minimal animations, focusing on smooth transitions between notes and highlighting during playback.
    * Accessibility features such as scalable fonts and voice-over support (future).
- Touch-friendly Controls: Ensure that all interactions (such as exercise navigation and playback controls) are intuitive for touch screens.

AI INTEGRATION POINTS:
- Natural Language Exercise Creation: Allow users to create exercises by providing natural language prompts (e.g., “Create a C major scale exercise” or “Generate a sight reading exercise in G minor”).
- Theory-Based Suggestions: Suggest scales, arpeggios, or exercises based on user-provided chords or progressions.
- Sight Reading Generator: Generate randomized or theory-driven sight-reading exercises for users to practice.
- Chord Progression Generator: Compose chord progressions based on style, key, or mood provided by the user.

FUTURE FEATURES (FOR FUTURE RELEASES):
- Real-Time Feedback: Analyze live input from users to provide pitch, timing, and accuracy feedback (future).
- Adaptive Practice Plans: Generate tailored practice routines based on user history, preferences, and goals.

TECHNICAL REQUIREMENTS:
- Kotlin for native Android development.
- Jetpack Compose for building the UI.
- OpenGL/Skia for rendering the interactive fretboard.
- SQLCipher for encrypted SQLite storage.
- VexFlow for rendering music notation (adapted for Android).
- Superpowered SDK or Oboe for low-latency audio playback (for future audio features).
- REST API integration with a cloud-based AI backend for exercise generation.

UI DESIGN REQUIREMENTS:
- Ensure the app is mobile-responsive with a clean, professional design that adapts well to both portrait and landscape orientations.
- Focus on smooth UI interactions, including fretboard note overlays, scrolling notation, and exercise execution with minimal latency.
- Incorporate adaptive elements based on user preferences (instrument, difficulty, music theory tags).

Please create this as a complete, production-ready application. Ensure the architecture is modular and maintainable to support future functionality such as real-time audio input analysis, backing tracks, tone generation, and adaptive practice plans.  Set up the project structure, implement all features, and make sure everything works together seamlessly. Focus on creating something that looks professional and that a musician would be excited about.

When you're done, provide instructions on how to run the application and test all features.

Update Todos
  ⎿  ☒ Create feature branch for the new application
     ☒ Set up project directory structure and examine existing files
     ☒ Create Android Kotlin project structure with proper Gradle configuration
     ☐ Implement core data models and protobuf schemas
     ☐ Set up SQLCipher database with Room integration
     ☐ Create Exercise Library with CRUD operations
     ☐ Implement Fretboard Visualizer using Jetpack Compose
     ☐ Build Notation Renderer for music display
     ☐ Create Exercise Engine for playback and execution
     ☐ Implement User Profiles system
     ☐ Build Customization Engine for exercise modification
     ☐ Add AI Composer Agent with REST API integration
     ☐ Implement offline mode capabilities
     ☐ Create main UI layout with Jetpack Compose
     ☐ Add theme support (dark/light) and accessibility features
     ☐ Test all features and create documentation