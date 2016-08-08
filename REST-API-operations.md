# The Flora-On API
This is experimental!
<table>
<thead><tr><th>Resource URL</th><th>Response</th><th>Description</th><th>Parameters</th></tr></thead>
<tbody>
<tr><td>/query</td><td>HTML table or a SimpleTaxonResult JSON</td><td>Execute a free query to be interpreted. This currently covers taxonomy, morphology and geography facets.</td><td><code>q</code>, <code>fmt</code>
</td></tr>
<tr><td>/lists/checklist</td><td>HTML table or a ChecklistEntry JSON</td><td>Returns the list of all accepted names, i.e. all leaf taxon nodes that are <code>current</code>.</td><td><code>fmt</code>
</td></tr>
</tbody>
</table>

## /update
| Path | Parameters |
|------|------------|
| /delete | `id` |
| /deleteleaf | `id` |
| /setsynonym | `from` `to` |
| /detachsynonym | `from` `to` |
| /add/link | `from` `to` `type` |
| /add/inferiortaxent | `parent` `name` `author` `rank` `sensu` `annot` `current` |
| /add/territory | `name` `shortName` `rank` `annot` |
| /add/taxent | `name` `author` `rank` |
| /update/taxent | `id` `name` `author` `rank` `sensu` `annotation` `current` `worldDistributionCompleteness` `oldId` `replace` |
| /update/territory | `id` `name` `shortName` `type` `theme` `checklist` |
