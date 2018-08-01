Screenplay is all about Actors executing *performable steps* which are defined within classes: tasks, actions & questions. As those steps are executed, Screenplay records them along with their outcomes. This enables the creation of reports detailing *what happened during the test*.

Report writing is set-up from the [Screenplay integration configuration]. The report may be produced in *a variety of formats* including plain-text, foldable & filterable HTML or raw JSON. Here is a sample of what a plain-text-format report might look like for a fictitious test scenario:

```
Feature: Adding random numbers together
Scenario: When Jane adds two dice rolls together, the result should be less than 13
*** Success ***
Given Jane can roll dice
Given Jane can add numbers together
 When Jane rolls two dice
          Jane rolls a die
          Result:4
          Jane rolls a die
          Result:1
 When Jane adds the numbers 4 and 1
 Then Jane reads the result
      Result:5
```

[Screenplay integration configuration]: IntegrationConfiguration

## Getting the most from reports
These are a few tips in order to get the best Screenplay reports.

* [Override `GetReport`] in your tasks
* Use [Object Formatters] for results and expected errors

[Override `GetReport`]: WritingTasks#GetReport
[Object Formatters]: ObjectFormatters