*The content below is only preliminary notes and not a complete wiki page.*

[Issue #164](https://github.com/csf-dev/CSF.Screenplay/issues/164) has been opened to write this page.

---

## Tasks
* Tasks compose actions, questions and other tasks
* They should take all of their parameters in their constructor
* Tasks should have no external dependencies, that's for actions and questions
* Use builder pattern to construct them using natural language
* Tasks may return a value, turning them into pseudo-questions