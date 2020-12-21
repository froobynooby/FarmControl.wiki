# Groups

Groups are sets of entities that have strict rules for membership. Groups have several properties

| Property      | Type          | Description          |
| ------------- | ------------- | ------------- |
| `type`        | List of `String` | A list of eligible types a group member can be. |
| `distance`    | `Number`      | The maximum distance an entity can be from another group member.  |
| `count`       | `Number`      | The minimum number of entities required for the group.  |
| `pure`    | `Boolean`      | Whether all of the group members must be of the same type.  |

## Example
The following group definition will capture any group of 10 cows or 10 pigs (but not 10 cows AND pigs) within a 5 block distance of each other.
```yaml
group:
  types:
    - "pig"
    - "cow"
  count: 10
  distance: 5
  pure: true
```