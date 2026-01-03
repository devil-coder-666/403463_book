# Tasks: Physical AI & Humanoid Robotics Technical Book

**Input**: Design documents from `/specs/001-physical-ai-book/`
**Prerequisites**: plan.md (required), spec.md (required for user stories)
**Tests**: Not applicable for documentation project

**Organization**: Tasks are grouped by implementation phase, mapped to user stories where applicable.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- Include exact file paths in descriptions

---

## Phase 1: Audit Existing Frontend

**Purpose**: Review current Docusaurus setup and fix any issues before proceeding

**User Stories Affected**: US1 (Navigation), US6 (Code Examples), US7 (Responsive), US9 (Dark Mode)

- [x] T001 Run `npm run build` in `frontend/` to identify broken links and build errors
- [x] T002 Review `frontend/docusaurus.config.js` for correct site title, URL, and metadata
- [x] T003 Check `frontend/sidebars.js` configuration and verify it uses correct sidebar ID
- [x] T004 Verify `frontend/docs/intro.md` exists and renders as homepage
- [x] T005 Test default theme, dark mode toggle, and responsive breakpoints
- [x] T006 Document all issues found in a fix report

---

## Phase 2: Information Architecture

**Purpose**: Create proper folder structure for all 4 modules and 17 chapter files

**User Stories Affected**: US1 (Navigation), US2-US5 (Content Access)

### Module 1: ROS 2 Structure

- [x] T007 [P] Create directory `frontend/docs/module-1-ros2/`
- [x] T008 [P] [US1] Create `frontend/docs/module-1-ros2/index.md` (Module 1 overview page)
- [x] T009 [P] [US2] Create `frontend/docs/module-1-ros2/01-ros2-architecture.md` (ROS 2 Architecture chapter)
- [x] T010 [P] [US2] Create `frontend/docs/module-1-ros2/02-nodes-topics-services.md` (Nodes, Topics, Services, Actions chapter)
- [x] T011 [P] [US2] Create `frontend/docs/module-1-ros2/03-rclpy-integration.md` (rclpy Integration chapter)
- [x] T012 [P] [US2] Create `frontend/docs/module-1-ros2/04-urdf-humanoids.md` (URDF for Humanoids chapter)

### Module 2: Digital Twin Structure

- [x] T013 [P] Create directory `frontend/docs/module-2-digital-twin/`
- [x] T014 [P] [US1] Create `frontend/docs/module-2-digital-twin/index.md` (Module 2 overview page)
- [x] T015 [P] [US3] Create `frontend/docs/module-2-digital-twin/01-digital-twin-concepts.md` (Digital Twin Concepts chapter)
- [x] T016 [P] [US3] Create `frontend/docs/module-2-digital-twin/02-gazebo-physics.md` (Gazebo Physics Simulation chapter)
- [x] T017 [P] [US3] Create `frontend/docs/module-2-digital-twin/03-sensor-simulation.md` (Sensor Simulation chapter)
- [x] T018 [P] [US3] Create `frontend/docs/module-2-digital-twin/04-unity-rendering.md` (Unity Rendering chapter)

### Module 3: NVIDIA Isaac Structure

- [x] T019 [P] Create directory `frontend/docs/module-3-isaac/`
- [x] T020 [P] [US1] Create `frontend/docs/module-3-isaac/index.md` (Module 3 overview page)
- [x] T021 [P] [US4] Create `frontend/docs/module-3-isaac/01-isaac-platform.md` (Isaac Platform Overview chapter)
- [x] T022 [P] [US4] Create `frontend/docs/module-3-isaac/02-isaac-sim.md` (Isaac Sim chapter)
- [x] T023 [P] [US4] Create `frontend/docs/module-3-isaac/03-isaac-gym.md` (Isaac Gym chapter)
- [x] T024 [P] [US4] Create `frontend/docs/module-3-isaac/04-isaac-manipulator.md` (Isaac Manipulator chapter)
- [x] T025 [P] [US4] Create `frontend/docs/module-3-isaac/05-isaac-navigation.md` (Isaac Navigation chapter)

### Module 4: Human-Robot Symbiosis Structure

- [x] T026 [P] Create directory `frontend/docs/module-4-symbiosis/`
- [x] T027 [P] [US1] Create `frontend/docs/module-4-symbiosis/index.md` (Module 4 overview page)
- [x] T028 [P] [US5] Create `frontend/docs/module-4-symbiosis/01-teleoperation.md` (Teleoperation chapter)
- [x] T029 [P] [US5] Create `frontend/docs/module-4-symbiosis/02-imitation-learning.md` (Imitation Learning chapter)
- [x] T030 [P] [US5] Create `frontend/docs/module-4-symbiosis/03-rl-humanoids.md` (RL for Humanoids chapter)
- [x] T031 [P] [US5] Create `frontend/docs/module-4-symbiosis/04-human-robot-interaction.md` (Human-Robot Interaction chapter)

### Configuration Updates

- [ ] T032 Update `frontend/sidebars.js` to include all 4 module folders with chapter structure
- [ ] T033 Update `frontend/docusaurus.config.js` with book metadata (title, tagline, favicon)
- [ ] T034 Add Prism language configurations for Python, C++, bash, YAML, XML in `docusaurus.config.js`

---

## Phase 3: Content Authoring

**Purpose**: Write complete content for all 16 chapters with code examples

**User Stories Affected**: US2-US5 (Module Content), US6 (Code Examples)

### Module 1 Content (The Robotic Nervous System - ROS 2)

- [ ] T035 [P] [US2] Write Chapter 1: ROS 2 Architecture and Philosophy in `frontend/docs/module-1-ros2/01-ros2-architecture.md`
- [ ] T036 [P] [US2] Write Chapter 2: Nodes, Topics, Services, and Actions in `frontend/docs/module-1-ros2/02-nodes-topics-services.md`
- [ ] T037 [P] [US2] Write Chapter 3: Bridging Python AI Agents to ROS Controllers using rclpy in `frontend/docs/module-1-ros2/03-rclpy-integration.md`
- [ ] T038 [P] [US2] Write Chapter 4: URDF for Humanoid Robots in `frontend/docs/module-1-ros2/04-urdf-humanoids.md`
- [ ] T039 [US2] Add learning objectives and summaries to each Module 1 chapter
- [ ] T040 [US2] Include Python and C++ code examples with proper syntax highlighting in Module 1 chapters

### Module 2 Content (The Digital Twin - Gazebo & Unity)

- [ ] T041 [P] [US3] Write Chapter 1: Digital Twin Concept for Robotics in `frontend/docs/module-2-digital-twin/01-digital-twin-concepts.md`
- [ ] T042 [P] [US3] Write Chapter 2: Physics Simulation in Gazebo in `frontend/docs/module-2-digital-twin/02-gazebo-physics.md`
- [ ] T043 [P] [US3] Write Chapter 3: Sensor Simulation (LiDAR, Depth Cameras, IMUs) in `frontend/docs/module-2-digital-twin/03-sensor-simulation.md`
- [ ] T044 [P] [US3] Write Chapter 4: Unity for High-Fidelity Rendering in `frontend/docs/module-2-digital-twin/04-unity-rendering.md`
- [ ] T045 [US3] Add learning objectives and summaries to each Module 2 chapter
- [ ] T046 [US3] Include Python, shell, and configuration code examples in Module 2 chapters

### Module 3 Content (The AI-Robot Brain - NVIDIA Isaac)

- [ ] T047 [P] [US4] Write Chapter 1: NVIDIA Isaac Platform Overview in `frontend/docs/module-3-isaac/01-isaac-platform.md`
- [ ] T048 [P] [US4] Write Chapter 2: Isaac Sim in `frontend/docs/module-3-isaac/02-isaac-sim.md`
- [ ] T049 [P] [US4] Write Chapter 3: Isaac Gym in `frontend/docs/module-3-isaac/03-isaac-gym.md`
- [ ] T050 [P] [US4] Write Chapter 4: Isaac Manipulator in `frontend/docs/module-3-isaac/04-isaac-manipulator.md`
- [ ] T051 [P] [US4] Write Chapter 5: Isaac Navigation in `frontend/docs/module-3-isaac/05-isaac-navigation.md`
- [ ] T052 [US4] Add learning objectives and summaries to each Module 3 chapter
- [ ] T053 [US4] Include Python and Isaac-specific code examples in Module 3 chapters

### Module 4 Content (The Human-Robot Symbiosis - Advanced Topics)

- [ ] T054 [P] [US5] Write Chapter 1: Teleoperation in `frontend/docs/module-4-symbiosis/01-teleoperation.md`
- [ ] T055 [P] [US5] Write Chapter 2: Imitation Learning in `frontend/docs/module-4-symbiosis/02-imitation-learning.md`
- [ ] T056 [P] [US5] Write Chapter 3: Reinforcement Learning for Humanoids in `frontend/docs/module-4-symbiosis/03-rl-humanoids.md`
- [ ] T057 [P] [US5] Write Chapter 4: Human-Robot Interaction (HRI) in `frontend/docs/module-4-symbiosis/04-human-robot-interaction.md`
- [ ] T058 [US5] Add learning objectives and summaries to each Module 4 chapter
- [ ] T059 [US5] Include Python and robotics code examples in Module 4 chapters

### Homepage and Module Indexes

- [ ] T060 [P] [US1] Update `frontend/docs/intro.md` with book introduction and module overview
- [ ] T061 [P] [US1] Add navigation overview and getting started guide to `frontend/docs/module-1-ros2/index.md`
- [ ] T062 [P] [US1] Add navigation overview to `frontend/docs/module-2-digital-twin/index.md`
- [ ] T063 [P] [US1] Add navigation overview to `frontend/docs/module-3-isaac/index.md`
- [ ] T064 [P] [US1] Add navigation overview to `frontend/docs/module-4-symbiosis/index.md`

---

## Phase 4: Frontend UI/UX Enhancement

**Purpose**: Customize styling for professional documentation appearance

**User Stories Affected**: US6 (Code Examples), US7 (Responsive), US9 (Dark Mode)

### Custom CSS Styling

- [ ] T065 [P] Create/update `frontend/src/css/custom.css` with professional documentation styling
- [ ] T066 [P] [US6] Customize code block styling (padding, font-family, line-height, copy button position)
- [ ] T067 [P] [US7] Add responsive breakpoints for tablet (768px) and mobile (480px) in `custom.css`
- [ ] T068 [P] [US7] Style sidebar for mobile (hamburger menu, collapsible sections) in `custom.css`
- [ ] T069 [P] [US9] Customize dark mode color scheme in `custom.css` for comfortable night reading
- [ ] T070 [P] Enhance typography (font sizes, line heights, heading styles) for readability in `custom.css`
- [ ] T071 [P] Add professional color palette appropriate for technical education in `custom.css`

### Navbar and Footer Customization

- [ ] T072 [P] Update navbar in `frontend/docusaurus.config.js` with book-specific labels (replace "Tutorial" with "Book")
- [ ] T073 [P] [US1] Update footer in `frontend/docusaurus.config.js` with book copyright and links
- [ ] T074 [P] Configure color mode defaults in `frontend/docusaurus.config.js` (respect system preference)

### Reading Experience

- [ ] T075 [P] [US6] Verify reading time indicators display on all chapter pages
- [ ] T076 [P] [US6] Configure previous/next navigation at bottom of all chapter pages in `docusaurus.config.js`
- [ ] T077 [P] [US7] Test and adjust spacing for mobile layouts in `custom.css`
- [ ] T078 [P] [US7] Ensure images scale properly on all screen sizes in `custom.css`

---

## Phase 5: Validation & Polish

**Purpose**: Verify all functionality works and fix any issues

**User Stories Affected**: All stories (US1-US9)

### Build and Link Verification

- [ ] T079 Run `npm run build` in `frontend/` to verify no build errors
- [ ] T080 [P] Verify all 17 chapter pages render correctly (no 404 errors)
- [ ] T081 [P] Test navigation between chapters using previous/next buttons
- [ ] T082 [P] Test sidebar expand/collapse functionality

### Search Functionality

- [ ] T083 [P] [US8] Configure search plugin in `frontend/docusaurus.config.js`
- [ ] T084 [P] [US8] Test search returns results from all modules within 500ms
- [ ] T085 [P] [US8] Verify search highlights matching terms on result pages

### Dark Mode Testing

- [ ] T086 [P] [US9] Test dark mode toggle on all pages
- [ ] T087 [P] [US9] Verify dark mode persists across page navigation
- [ ] T088 [P] [US9] Test system preference detection for dark mode

### Code Example Testing

- [ ] T089 [P] [US6] Verify syntax highlighting works for Python, C++, bash, YAML
- [ ] T090 [P] [US6] Test copy button functionality on all code blocks
- [ ] T091 [P] [US6] Verify code blocks render correctly in dark mode

### Responsive Testing

- [ ] T092 [P] [US7] Test on desktop browser (sidebar visible alongside content)
- [ ] T093 [P] [US7] Test on tablet browser (collapsible sidebar)
- [ ] T094 [P] [US7] Test on mobile browser (hamburger menu navigation)

### Performance and Accessibility

- [ ] T095 [P] Run Lighthouse audit targeting 90+ scores for Performance, Accessibility, Best Practices, SEO
- [ ] T096 [P] Verify keyboard navigation works for all interactive elements
- [ ] T097 [P] Check color contrast meets WCAG 2.1 AA guidelines
- [ ] T098 [P] Test with screen reader (if available) for accessibility compliance

### Final Polish

- [ ] T099 [P] Review all content for consistency in tone and formatting
- [ ] T100 [P] Verify all code examples are correctly formatted and copyable
- [ ] T101 [P] Check all images have proper alt text
- [ ] T102 [P] Final validation report and documentation of any remaining issues

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Audit)**: No dependencies - start immediately
- **Phase 2 (Information Architecture)**: Depends on Phase 1 completion
- **Phase 3 (Content Authoring)**: Depends on Phase 2 completion
- **Phase 4 (UI/UX)**: Can start after Phase 2 (structure in place), ideally after Phase 3 content
- **Phase 5 (Validation)**: Depends on all previous phases being complete

### Within Phase Dependencies

- Phase 2: All directory creation tasks (T007, T013, T019, T026) can run in parallel
- Phase 2: Module folder creation must complete before chapter file creation in that folder
- Phase 3: Content tasks within each module can run in parallel
- Phase 4: CSS and config tasks can run in parallel
- Phase 5: All validation tasks marked [P] can run in parallel

### User Story Completion Order

1. **US1 (Navigation)**: Complete after Phase 2 and T032 (sidebar configuration)
2. **US2 (Module 1)**: Complete after T035-T040 (content written)
3. **US3 (Module 2)**: Complete after T041-T046 (content written)
4. **US4 (Module 3)**: Complete after T047-T053 (content written)
5. **US5 (Module 4)**: Complete after T054-T059 (content written)
6. **US6 (Code Examples)**: Complete after Phase 4 styling (T065-T078)
7. **US7 (Responsive)**: Complete after Phase 4 responsive work (T067-T068, T077-T078, T092-T094)
8. **US8 (Search)**: Complete after T083-T085 (search configuration and testing)
9. **US9 (Dark Mode)**: Complete after T069, T086-T088 (dark mode styling and testing)

---

## Parallel Opportunities

### Within Phase 2 (Information Architecture)
```bash
Task: Create Module 1 directory and files
Task: Create Module 2 directory and files
Task: Create Module 3 directory and files
Task: Create Module 4 directory and files
```
All 4 module structures can be created in parallel.

### Within Phase 3 (Content Authoring)
```bash
Task: Write Module 1 Chapter 1
Task: Write Module 1 Chapter 2
Task: Write Module 1 Chapter 3
Task: Write Module 1 Chapter 4
```
Content within each module can be written in parallel.

### Within Phase 5 (Validation)
```bash
Task: Test dark mode toggle
Task: Test code copy button
Task: Test responsive breakpoints
Task: Test search functionality
```
All validation tests marked [P] can run in parallel.

---

## Implementation Strategy

### MVP First (User Story 1 - Navigation)

1. Complete Phase 1: Audit Existing Frontend
2. Complete Phase 2: Information Architecture (T001-T034)
3. **STOP and VALIDATE**: Test navigation sidebar and module/chapter links
4. Deploy/demo if ready

### Incremental Delivery

1. Complete Audit + Information Architecture → Foundation ready
2. Add Module 1 Content → Test independently → Deploy/Demo
3. Add Module 2 Content → Test independently → Deploy/Demo
4. Add Module 3 Content → Test independently → Deploy/Demo
5. Add Module 4 Content → Test independently → Deploy/Demo
6. Add UI/UX enhancements → Deploy/Demo
7. Final validation → Complete

### Parallel Team Strategy

With multiple developers:
1. Team completes Audit + Information Architecture together
2. Once structure is complete:
   - Developer A: Module 1 Content
   - Developer B: Module 2 Content
   - Developer C: Module 3 Content
   - Developer D: Module 4 Content
3. Developer E: UI/UX enhancements (can work in parallel)
4. All converge for validation phase

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Tasks** | 102 |
| **Phase 1 (Audit)** | 6 tasks |
| **Phase 2 (Information Architecture)** | 34 tasks |
| **Phase 3 (Content Authoring)** | 30 tasks |
| **Phase 4 (UI/UX Enhancement)** | 14 tasks |
| **Phase 5 (Validation & Polish)** | 18 tasks |
| **Parallelizable Tasks** | ~60 tasks marked with [P] |
| **User Stories** | 9 (US1-US9) |
| **Modules** | 4 (16 chapters + 4 index pages + 1 homepage) |

### Independent Test Criteria per User Story

| User Story | Independent Test |
|------------|-----------------|
| US1 (Navigation) | Load homepage, verify 4 modules visible in sidebar, navigate to any chapter in under 3 clicks |
| US2 (Module 1) | Navigate to Module 1, verify all 4 chapters present with substantial content |
| US3 (Module 2) | Navigate to Module 2, verify all 4 chapters present with substantial content |
| US4 (Module 3) | Navigate to Module 3, verify all 5 chapters present with substantial content |
| US5 (Module 4) | Navigate to Module 4, verify all 4 chapters present with substantial content |
| US6 (Code Examples) | View any chapter with code, verify syntax highlighting and copy button work |
| US7 (Responsive) | Resize browser, verify layout adapts (sidebar collapses on mobile) |
| US8 (Search) | Search for a term, verify results appear within 500ms |
| US9 (Dark Mode) | Toggle dark mode, verify theme changes correctly |

### Suggested MVP Scope

Focus on completing **Phase 1 + Phase 2 + Phase 3 for Module 1** first to deliver a working MVP with:
- Working Docusaurus setup
- Proper navigation sidebar
- Module 1 (ROS 2) content complete
- Basic styling functional

Then incrementally add remaining modules, UI enhancements, and validation.

---

## Notes

- **[P] tasks** = different files, no dependencies, can run in parallel
- **[US1], [US2], etc.** labels map tasks to specific user stories for traceability
- All work must be done inside `frontend/` directory as per constraints
- No backend or database required (static site)
- Code examples primarily in Python with C++, bash, YAML for robotics context
