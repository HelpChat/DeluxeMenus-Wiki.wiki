<!-- TITLE: Requirements -->

## Syntax
This is the syntax for the requirement(s).  
Replace `[requirement-type]` with one of the requirements listed below.  
Also make sure to use the right requirement (`view_requirement`, `left_click_requirement`, `right_click_requirement` or `open_requirement`) depending on where you want to use it.

> ```yaml
> view_requirement: # Can also be click or open_requirement
>   requirements:
>     requirement_name: # Can be anything but it must be unique if you use more than 1 requirement
>       [requirement-type]
> ```

For `right/left_click_requirement` you can add `deny_commands:` so when the requirements aren't true it will run the commands under `deny_commands:`. deny commands can be any of [[this|Item#normal-tags]].
> ```yaml
> left_click_requirement: # or right_click_requirement:
>   requirements:
>     requirement_name: # Can be anything but it must be unique if you use more than 1 requirement
>       [requirement-type]
>   deny_commands:
>   - '[message] &cyou don''t have access for this item.'
> ```

## **Has permission** 
Checks, if a user has a certain permission
> ```yaml
> type: has permission
> permission: your.permission.here
> ```

## **Has money**
Checks, if a player has enough money \([Vault](https://dev.bukkit.org/projects/vault) required)
>```yaml
> type: has money
> amount: 100
> ```

## **Has item**
Checks, if a player has a certain item
> ```yaml
> type: has item
> material: STONE
> data: 1
> amount: 32
> name: 'Example name'
> lore:
> - 'Example lore 1'
> - 'Example lore 2'
> ```

## **Javascript**
Evaluates a javascript expression that must return true or false
> ```yaml
> type: javascript
> expression: '%vault_eco_balance% >= 100'
> ```

## **String equals**
Checks, if string **input:** equals to string **output:**
> ```yaml
> type: string equals
> input: '%player_name%'
> output: 'aBooDyy'
> ```

## **String equals ignorecase**
Checks, if string **input:** equals to string **output:** but it ignores case
> ```yaml
> type: string equals ignore case
> input: '%player_name%'
> output: 'aboodyy'
> ```

## **String contains**
Checks, if string **input:** contains string **output:**
> ```yaml
> type: string contains
> input: '%player_name%'
> output: 'A'
> ```

## **Comparators**
Compares `input:` with `output:` and returns true or false, depending on which type of comparison you choosed.
> ```yaml
> type: (==, >=, <=, !=, >, <)
> input: '17'
> output: '100'
> ```

#### Available options
| Option: | Description:                                            |
| ------- | ------------------------------------------------------- |
| `==`    | `input:` is equal as `output:`                          |
| `>=`    | `input:` is equal or higher than `output:`              |
| `<=`    | `input:` is equal or smaller than `output:`             |
| `!=`    | `input:` is NOT equal to `output:` (Is higher or lower) |
| `>`     | `input:` is higher than `output:`                       |
| `<`     | `input:` is lower than `output:`                        |