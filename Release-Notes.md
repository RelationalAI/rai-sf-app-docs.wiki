## Feb 23, 2024 3:30pm PT - 2024.2.22-b21c7c0 Release Notes 

### New features and enhancements
* `relationalai.api.list_transaction_outputs` added to enable connecting RAI tooling (e.g. VSCode and PyRel) to RAI hosted on Snowflake
* Improved observability for graph algorithms (Label Propagation, Infomap and Louvain), including progress logging and termination status.
Extend Label Propagation algorithm with more robust handling around some of the possible graph shape-dependent cases of non convergence.

### Known issues
* Deleting a RAI database that is the target of a Data Stream breaks the Data Stream, and prevents new Data Streams from being created on the source table of the original Data Stream
<br />

## Feb 23, 2024 9:37am PT - 2024.2.21-655e25a Release Notes (with breaking changes)

### New features and enhancements
* Documentation moved out of the Streamlit app to a GitHub Wiki https://github.com/RelationalAI/rai-sf-app-docs/wiki, to increase usability and ease of maintenance
* `relationalai.api.exec_into` now returns an object, conveying the rows returned, target table, and RAI transaction ID
* `relationalai.api.load_data` now declares that it RETURNS OBJECT explicitly; it always was returning an object but previously was declared RETURNS VARIANT
* Enable users to configure and tune graph algorithms parameters, such as maximum number of iterations for Label Propagation and Infomap (please refer to the graph algorithms library documentation for the full list of user facing parameters).

### Fixes
* Stopped logging exception details to prevent un-reviewed error/exception content from being sent automatically to the shared event table
* Fix some attributes in list engines being mixed up
* Ensure transaction cancellation is working as expected for graph algorithms Label Propagation, Infomap and Louvain. 

### Breaking changes
* Changed interface to create data streams to no longer require passing in redundant values
  * Existing Data Streams need to be recreated
* User access to Service Functions in the SPCS schema removed; use the corresponding functions/procedures in the API schema instead



