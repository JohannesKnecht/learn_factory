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

Use spaced repetition with active retrieval to strengthen recall over time, and spaced independent practice to develop fluency in prerequisite procedures. Look for reliable performance after a delay, without hints or substantial reconstruction. An immediate correct response after instruction is not sufficient evidence of durable mastery. If prerequisite knowledge is still effortful or unreliable, strengthen it before introducing the dependent concept. Continue with unrelated ready objectives when appropriate. See the [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check) for the readiness check.

### 3. Teach before testing

Use a consistent progression:

1. **Information:** Introduce the idea, define unfamiliar terms, explain the notation and show the principle in a simple setting.
2. **Worked examples:** Demonstrate how to apply the idea. Show each meaningful step, why it is valid and how to arrive at the answer. Start with the simplest useful case.
3. **Independent practice:** Ask the learner to apply the same principle without seeing the solution. Increase complexity only within the established prerequisites.
4. **Feedback:** After an attempt, show whether the result is correct and explain the decisive reasoning. If needed, revisit the explanation and offer another attempt with a different example.

The first independent task must be solvable from the explanation, the worked examples and established prerequisites. An optional diagnostic question can check *existing* knowledge, but must not assume a new idea has already been taught.

### 4. Design practice that actually tests the objective

Vary the situations, values or representations in ways that require the learner to use the intended idea, not merely copy numbers from an example. Introduce those variations gradually.

Keep tasks unambiguous. Supply the facts, units and conventions needed to solve them. Do not reveal the answer in the question, an illustration, nearby tasks or answer choices. If using multiple choice, include a clearly correct option and plausible alternatives based on meaningful mistakes.

Solve each final task as a learner would, without looking at the intended answer. Check the answer, conditions, units and feedback, including boundary cases when relevant. Recheck all affected variants whenever a rule or example changes.

### 5. Separate understanding, recall and application

The explanation and examples build understanding. Independent practice tests whether the learner can use the idea. Flashcards preserve individual definitions, symbols, rules and other facts using active recall.

Create recall cards for knowledge worth remembering, not a second copy of the lesson. Follow [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation). A learner must encounter the underlying idea before being asked to recall it. Once a recall attempt begins, do not allow navigation back to the answer or explanation within that attempt.

### 6. Revisit knowledge over time

Use performance on independent practice and later retrieval to decide whether the learner needs further practice. Completing a page, viewing an explanation or making a single lucky choice is not proof of mastery.

For mastery-based progression, define what successful independent performance looks like for each objective. When a learner struggles, identify the missing concept or skill, provide targeted guidance and then reassess with a fresh task. Unlock dependent objectives when the required knowledge is sufficiently established. Do not prescribe one universal number of correct answers or one fixed review interval for every skill.

Schedule reviews of previously learned material at intervals adapted to recall performance, and provide appropriate additional practice when it is not. Mix established related skills where doing so requires the learner to choose the right approach. Do not interleave unfamiliar procedures before introducing them.

Keep recall performance and practical skill performance distinct: remembering a rule does not establish that the learner can apply it.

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
- Is all essential prior knowledge sufficiently durable and fluent to leave working memory available for the new idea?
- Does the explanation precede examples, and examples precede independent tasks?
- Can the learner solve the first task without guessing or looking up an untaught idea?
- Are the examples and practice aligned with the objective, with accurate and useful feedback?
- Are all answers correct in the final task wording and presentation?
- Do the recall cards test only individual retained facts?
- Can the learner progress independently and revisit weak knowledge?
- Does the course graph remain consistent after this change?

If a lesson fails a check, repair the specific problem before treating it as ready.

## Related guides

- [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check): Verification of required prior knowledge.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph): Concepts, prerequisite edges and learning paths.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
