# EduNexus — Development Roadmap

## Development Strategy

EduNexus will be developed in incremental phases.

Each phase should produce a working result that can be tested before moving to the next stage.

The roadmap is provisional and may change based on team capacity, user feedback, and technical requirements.

## Phase 1 — Project Foundation

**Objective:** Establish the project structure and development workflow.

Tasks:
- Create the GitHub repository.
- Establish the frontend and backend structure.
- Define coding conventions.
- Prepare project documentation.
- Configure development environments.
- Establish Git branching and commit practices.

Deliverable: A documented repository ready for development.

## Phase 2 — Core Application

**Objective:** Build the basic platform.

Tasks:
- Set up the FastAPI backend.
- Set up the React frontend.
- Establish frontend-backend communication.
- Configure PostgreSQL.
- Implement authentication.
- Introduce student, teacher, and administrator roles.
- Create basic dashboards.

Deliverable: Users can access the platform according to their roles.

## Phase 3 — Academic Structure

**Objective:** Organize university learning.

Tasks:
- Implement academic courses.
- Add the seven initial subjects.
- Organize subjects into topics and lessons.
- Support educational material uploads.
- Implement student enrollment and course access.

Deliverable: Teachers and students can work with organized academic courses.

## Phase 4 — Assignment Management

**Objective:** Establish a complete assignment workflow.

Tasks:
- Teachers create assignments.
- Students view requirements and deadlines.
- Students submit files or enter work through supported interfaces.
- Store submission history.
- Support resubmissions.
- Provide teacher feedback.
- Implement basic assignment statuses.

Deliverable: Assignments can be created, submitted, reviewed, and tracked.

## Phase 5 — Assignment Evaluation

**Objective:** Evaluate submitted work appropriately.

Initial focus: Object-Oriented Programming assignments.

Tasks:
- Validate file names and extensions.
- Check expected project structures.
- Compile and execute submissions in an isolated environment.
- Run automated tests.
- Report errors and test results.
- Support teacher-defined rubrics and manual review.

Later expansion:
- Mathematical answer evaluation.
- Physics problem evaluation.
- Laboratory report evaluation.
- Academic English assessment.
- Reading comprehension assessment.

Deliverable: A reliable initial evaluation system.

## Phase 6 — Knowledge Verification

**Objective:** Check student understanding after assignments.

Initial proposed settings:
- Five questions.
- Ten seconds per question.
- Minimum three correct answers.
- Randomized questions and order.

Tasks:
- Create question banks.
- Connect questions to assignments and learning objectives.
- Implement server-side timing and scoring.
- Store assessment attempts.
- Display results.
- Allow teacher configuration and exceptional overrides.

Deliverable: Students demonstrate their understanding after completing assignments.

## Phase 7 — Interactive Learning and Progress

**Objective:** Make learning more visual and measurable.

Tasks:
- Add interactive programming demonstrations.
- Introduce mathematical visualizations.
- Add physics simulations where appropriate.
- Visualize experimental data.
- Track completed topics and assessment history.
- Identify common student difficulties.

Deliverable: Students can explore concepts and monitor their progress.

## Phase 8 — Roadmaps and Personal Development

**Objective:** Help students understand what to learn next.

Tasks:
- Define subject prerequisites.
- Map academic topics to practical skills.
- Introduce career-oriented learning paths.
- Identify skill gaps based on assessment evidence.
- Develop personalized learning priorities.
- Introduce a My Focus section with manageable next steps.

Deliverable: Students can see their learning direction and development milestones.

## Phase 9 — AI and Advanced Capabilities

**Objective:** Introduce additional intelligent learning support.

Tasks:
- AI-assisted concept explanations.
- Personalized practice recommendations.
- Teacher assistance with educational content.
- Analysis of common learning difficulties.
- Personal knowledge and function library.
- Advanced analytics.
- More sophisticated subject-specific evaluation.

Deliverable: An expanded learning and development platform.

## MVP Definition

The first usable version should focus on:

1. Authentication and user roles.
2. Courses and subjects.
3. Educational material management.
4. Assignment creation and submission.
5. Basic file validation.
6. Initial programming assignment evaluation.
7. Knowledge verification.
8. Basic grading and feedback.
9. Student progress.
10. Teacher dashboard.

Advanced AI, career roadmaps, complex simulations, and support for every assignment type should come later.

## Development Rule

Do not move to a more advanced feature simply because it sounds interesting.

Prioritize:
- Working functionality.
- Security and reliability.
- Test coverage.
- Clear user workflows.
- Feedback from actual students and teachers.

Every major phase should have measurable completion criteria.