# Learn Factory

A practical guide to designing lessons and courses. The goal is to take a learner from understanding a new idea to applying it independently and retaining the knowledge over time.

## What makes a good lesson?

### 1. Start with one clear learning objective

Describe what the learner should be able to explain, recognize or do after the lesson. Name the smallest meaningful step that can be taught and assessed on its own.

A lesson should be short enough to work through in one sitting, but complete enough to make that step understandable. Split a lesson when it introduces unrelated skills or needs substantial new prerequisite knowledge.

### 2. Establish prerequisites first

Decide what the learner needs to know before reading the explanation or attempting any task. Check the vocabulary, notation, representations, rules and intermediate operations.

Use the [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph) to connect those dependencies and the [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check) to verify them. A lesson must not depend on concepts that appear only later. Do not hide a second lesson inside a worked example or a feedback message.

**Prerequisite mastery and working memory.** Teaching a prerequisite once is not enough. Before introducing a dependent concept, establish its foundations in long-term memory so that the learner can recall and use them accurately and with little conscious effort. The design goal is to preserve as much working memory as possible for the new idea rather than spending it on reconstructing the basics.

Design recall and independent practice activities that allow the foundations to be reinforced over time. The authoring task is to identify the prerequisites; the application decides when an individual learner has retained them sufficiently to proceed. See [OSBLP learning progression](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md) for the proposed readiness policy.

### 3. Teach before testing

Use a consistent progression:

1. **Information:** Introduce the idea, define unfamiliar terms, explain the notation and show the principle in a simple setting.
2. **Worked examples:** Demonstrate how to apply the idea. Show each meaningful step, why it is valid and how to arrive at the answer. Start with the simplest useful case.
3. **Independent practice:** Ask the learner to apply the same principle without seeing the solution or consulting the instructional material. Increase complexity only within the established prerequisites.
4. **Feedback:** After an attempt, show whether the result is correct and explain the decisive reasoning. If needed, revisit the explanation and offer another attempt with a different example.

The first independent task must be solvable from the explanation, the worked examples and established prerequisites. Once independent assessment begins, the learner must not be able to reopen explanations, worked examples, previous solutions or other aid material until the attempt is finished. Supply only the information and tools inherent to the task. An optional diagnostic question can check *existing* knowledge, but must not assume a new idea has already been taught.

### 4. Design practice that actually tests the objective

Vary the situations, values or representations in ways that require the learner to use the intended idea, not merely copy numbers from an example. Introduce those variations gradually.

Keep tasks unambiguous. Supply the facts, units and conventions needed to solve them. Do not reveal the answer in the question, an illustration, nearby tasks or answer choices. If using multiple choice, include a clearly correct option and plausible alternatives based on meaningful mistakes.

Solve each final task as a learner would, without looking at the intended answer. Check the answer, conditions, units and feedback, including boundary cases when relevant. Recheck all affected variants whenever a rule or example changes.

### 5. Separate understanding, recall and application

The explanation and examples build understanding. Independent practice tests whether the learner can use the idea. Flashcards preserve individual definitions, symbols, rules and other facts using active recall.

Create recall cards for knowledge worth remembering, not a second copy of the lesson. Follow [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation). A learner must encounter the underlying idea before being asked to recall it. Once a recall attempt begins, do not allow navigation back to the answer or explanation within that attempt.

### 6. Revisit knowledge over time

Use performance on independent practice and later retrieval to decide whether the learner needs further practice. Completing a page, viewing an explanation or making a single lucky choice is not proof of mastery.

For mastery-based progression, define what successful independent performance looks like for each objective. When a learner struggles, identify the missing concept or skill, provide targeted guidance and then reassess with a fresh task. The application handles individual progression according to its [learning progression policy](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md). Do not prescribe one universal number of correct answers or one fixed review interval for every skill.

**Apply spaced repetition to both facts and lessons.** Definitions, symbols, formulas and other individual facts are reviewed through flashcards. Skills learned in lessons must also be assessed repeatedly at spaced intervals through fresh, equivalent independent tasks. Use an adaptive scheduler such as FSRS for both types of review, with the schedule responding to the learner's own performance. Do not assume that reviewing a card also reviews or preserves the corresponding applied skill.

A scheduled lesson review is an unaided assessment, not a rereading of the lesson. Present a fresh task that tests the same objective without showing the explanation, worked examples, solutions or aid material. Keep those resources inaccessible during the attempt, including through back navigation. Record the learner's independent result before showing feedback or reopening instructional material. If the learner needs help, treat that as a need for further practice rather than evidence of independent mastery; provide guidance after the attempt and reassess with another task.

Use separate evidence for factual recall and independent application. Both use the same principle of adaptive spacing, but their intervals may differ because remembering a rule and applying it are distinct abilities. Mix established related skills where doing so requires the learner to choose the right approach. Do not interleave unfamiliar procedures before introducing them.

## Building a course

- Define a coherent target and break it into teachable concepts and skills.
- Connect the individual lesson objectives through required prior knowledge, including relevant prerequisites across courses.
- Start with accessible foundational lessons. Add only the prerequisites the learner actually needs, not every remotely related topic.
- Order lessons so that every necessary idea is available before its first use. Multiple independent branches may be learned in different valid orders.
- Reuse an existing prerequisite rather than creating duplicate lessons. Avoid reintroducing a concept merely because it appears in a different course.
- Introduce core ideas before their special cases and combinations. Include independent application at each stage.
- Keep unfinished objectives separate from material that is ready to learn. A coherent, dependency-complete module is more useful than a large collection of incomplete lessons.
- Review affected downstream lessons when a definition, notation, skill or dependency changes.

## A quick quality check

- Is the objective clear and assessable?
- Are all essential prerequisites represented, with suitable activities to develop durable and fluent knowledge?
- Does the explanation precede examples, and examples precede independent tasks?
- Can the learner solve the first task without guessing or looking up an untaught idea?
- Are the examples and practice aligned with the objective, with accurate and useful feedback?
- Are all answers correct in the final task wording and presentation?
- Do the recall cards test only individual retained facts?
- Are lesson-level skills reviewed over spaced intervals independently of flashcards, without access to explanations or worked examples during assessment?
- Can the learner progress independently and revisit weak knowledge?
- Does the course graph remain consistent after this change?

If a lesson fails a check, repair the specific problem before treating it as ready.

## Related guides

- [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check): Verification of required prior knowledge.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph): Concepts, prerequisite edges and learning paths.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
