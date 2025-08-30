# System Architecture

## Overview
The Playlist Manager follows a layered architecture with clear separation of concerns, following best practices for maintainability and testability.

## Architectural Pattern
**Model-View-Controller (MVC) Pattern**


## Layer Responsibilities

### 1. Model Layer
**Location:** `models/` package  
**Purpose:** Represent application data and business logic

**Classes:**
- `Song`: Represents a music track
- `Playlist`: Represents a collection of songs  
- `PlaylistSong`: Represents the many-to-many relationship

### 2. Controller Layer
**Location:** `controllers/` package  
**Purpose:** Handle business logic and coordinate between models and views

**Classes:**
- `SongAPI`: Manages song operations
- `PlaylistAPI`: Manages playlist operations
- `PlaylistSongAPI`: Manages song-playlist relationships

### 3. View Layer
**Location:** `Main.kt`  
**Purpose:** Handle user interaction and display output

**Components:**
- Console menu interface
- User input handling
- Result display

### 4. Utilities Layer
**Location:** `utils/` package  
**Purpose:** Provide reusable helper functions

**Components:**
- `UserInput`: Handles console input validation

## Data Flow

1. **User Interaction**: View layer receives user input
2. **Request Processing**: Controller processes the request
3. **Data Manipulation**: Model layer updates data state
4. **Response Generation**: Controller prepares response
5. **Output Display**: View layer shows results to user

## Design Decisions

### 1. Separation of Concerns
- Models know only about data
- Controllers handle business logic
- Views handle presentation
- Utilities provide reusable functions

### 2. Testability
- Clear interfaces between layers
- Dependency-free models
- Mockable controller methods

### 3. Scalability
- Modular design allows easy extension
- New features can be added as new controllers
- Data model can evolve independently

## Technical Stack

### Languages & Frameworks
- **Kotlin**: Primary programming language
- **Gradle**: Build automation and dependency management
- **JUnit 5**: Testing framework
- **JaCoCo**: Code coverage tool

### Development Tools
- **GitHub Actions**: CI/CD pipeline
- **IntelliJ IDEA**: Primary development IDE
- **Git**: Version control system

## Future Considerations

### Potential Enhancements
1. **Database Integration**: Replace in-memory storage with persistent storage
2. **REST API**: Expose functionality via HTTP endpoints
3. **Graphical UI**: Replace console interface with GUI
4. **Authentication**: Add user management and access control

### Scalability Improvements
1. **Caching**: Implement caching for frequent operations
2. **Background Processing**: Move heavy operations to background jobs
3. **Microservices**: Split into separate services for songs, playlists, etc.

---

*For architecture questions or suggestions, please open an issue in the main repository.*