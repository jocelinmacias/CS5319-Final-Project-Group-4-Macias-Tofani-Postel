# SmartStudy: AI-Powered Collaborative Study Planning System

## Team Members
- Jocelin Macias (Frontend & UI)
- Cameron Tofani (Architecture & Backend)
- Abby Postel (Database & Integration)

---

## Project Overview
SmartStudy is a web-based platform that helps students plan, track, and improve their study habits using AI-driven recommendations and collaborative study groups.

The system supports:
- Study plan generation
- Progress tracking
- Group collaboration
- AI-based schedule recommendations

---

## System Features Implemented
- User authentication (login/signup)
- Course and deadline setup
- Study plan generation with scheduling logic
- Progress tracking with visual feedback
- Study group collaboration and check-ins
- AI-powered recommendation system (accept/edit/reject workflow)

---

## Architecture Overview

We implemented and evaluated two architectural styles:

### Selected Architecture: Layered Monolith
- Easier to develop and test
- Faster integration between components
- Better suited for small team and prototype

### Unselected Architecture: Microservices
- More scalable and modular
- Higher complexity due to distributed services
- Requires API gateway and service coordination

---

## Key Differences Between Architectures

| Feature | Monolith | Microservices |
|--------|--------|--------------|
| Complexity | Low | High |
| Scalability | Limited | High |
| Development Speed | Fast | Slower |
| Deployment | Simple | Complex |

---

## Architecture Decision Rationale

After implementing and evaluating both architectural styles, we selected the **Layered Monolithic Architecture** as the final design for SmartStudy.

### Reasons for Selection:
- **Lower Development Complexity:**  
  The monolithic structure allowed faster implementation and easier debugging for a small team.

- **Better Integration:**  
  All components (planning, tracking, AI, and groups) are tightly integrated, reducing overhead from inter-service communication.

- **Faster Development Timeline:**  
  Since this project is a prototype with limited time, the monolith enabled rapid progress without needing to manage multiple services.

- **Simpler Deployment and Testing:**  
  A single deployable system made it easier to test end-to-end functionality and ensure system reliability.

### Tradeoffs:
- While microservices offer better scalability and modularity, they introduce:
  - Increased system complexity
  - Communication overhead between services
  - More difficult debugging and deployment

For this reason, the monolithic architecture was the most practical and effective choice for this project.

---

## How to Run the Project

### Selected Architecture

1. Navigate to:
```bash
cd Selected/
```
2. Install dependencies:
```bash
npm install
```
3. Start frontend:
```bash
npm start
```
4. Start backend:
```bash
uvicorn main:app --reload
```
### Unselected Architecture
1. Navigate to:
  ```bash
cd Unselected/
```
2. Start services individually (example):
``` bash
python auth_service.py
python study_plan_service.py
```

## AI Integration
The AI module:
- Analyzes study behavior
- Suggests schedule improvements
- Recommends topics to prioritize
  
## Users can:
- Accept
- Edit
- Reject suggestions
  
##  Demo & Presentation
Presentation Video: [PASTE YOUTUBE LINK]
Slides: Located in /presentation

## Contributions
Jocelin Macias: 
Designed and implemented frontend using React
Built dashboard, onboarding, and AI interface
Integrated frontend with backend APIs
Focused on usability and user experience design

Cameron Tofani: 
Designed system architecture for both implementations
Implemented backend logic and API endpoints
Integrated AI recommendation system
Led architectural evaluation and comparison

Abby Postel: 
Designed database schema and data models
Implemented data storage and retrieval logic
Assisted with backend integration and testing
Supported system evaluation and performance analysis

## Notes for Grader
Both architectures were implemented and tested as required by the project guidelines
Both architectures are organized into separate folders:
/Selected
/Unselected
Instructions for running each system are included above
Screenshots and diagrams are located in /docs
