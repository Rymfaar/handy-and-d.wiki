The general commit structure should follow this structure :

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

> The following guide has been inspired from [this](https://www.conventionalcommits.org/en/v1.0.0/) documentation.


The main commit section needs a type and a description.


# Types and description

| Type | Meaning |
| ------ | ------ |
| **feat** | New feature added |
| **fix** | Bug fix | 
| **doc** | Addition or change of documentation |
| **style** | Coding style change not affecting the overall program's behavior |
| **refractor** | Change in code not affecting the overall program's behavior (ex: *function redesign*) |
| **perf** | Change in code increasing overall program performance |
| **test** | Any changes to potential tests |
| **chore** | Change in build, compilation, use of external library or any external tool |
| **-wip** | *Work in progress* - Non-finished work |
| **merge** | Conflict resolution during a rebase or merge |
| **other** | Other change |

- Each commit message must contain only one tag per message except **-wip** ;
> The **-wip** type is a complementary type and should be used with another type, e.g. `chore-wip(architecture): implementing MVVM`.
- Try keeping the description as short as possible. Complete in the body ;


# Breaking changes

Breaking changes should be committed with a `!`. If necessary, the change should be described in the body using `BREAKING CHANGE:` right before, e.g. `chore(architecture)!: MVVM implemented`


# Examples

### Breaking changes commit message

```
chore!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
```


### Commit message with no body

```
docs: correct spelling of CHANGELOG
```


### Commit message with scope

```
feat(lang): add polish language
```

### Commit message with multi-paragraph body and multiple footers

```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts that were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123
```