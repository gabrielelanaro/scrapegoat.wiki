The main workflow is:

1. Extract the page from the web -> `PageExtractor`
  * Screenshot
  * Rendered DOM
  * Computed Styles of the elements
2. Store information regarding a page -> `PageStore`
  * All the information needs to be cached for future use
  * Stored information should be timestamped
3. Extract labels from a page
  * `RuleLabeler` can extract using rule
  * `AutoLabeler` extract using ml
4. Store the label -> `PageStore`

Utilities that we also need:
1. Display the labels in a convenient way `PageDiagnostics`
2. AutoTrainer: a trainer for AutoLabeler that uses active learning