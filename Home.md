Welcome to the `yatr` wiki!

Here we'll look at general guidelines for creating a task file.

## File with tasks

As previously noted, you can use **any** file format for tasks. Currently, `yatr` supports the following formats:

- JSON
- YAML
- TOML
- Terraform, HCL

In this case, the structure of the task file will be the same for all formats. Let's take the JSON file format as an example:

```json
{
  "name": "My tasks set",
  "description": "This is my set of tasks",
  "tasks": [
    {
      "name": "task 1",
      "description": "print string from the task 1",
      "is_async": false,
      "is_sudo": false,
      "exec": ["echo", "hello, world!"]
    }
  ]
}
```

Structure for tasks set:

| Option | Description | Type | Is required? | Default value |
| --- | --- | --- | --- | --- |
| `name` | Name of tasks set | `string` | yes |  |
| `description` | Description of tasks set | `string` | no | `""`|
| `tasks` | List with single tasks objects | `list` | yes |  |

Structure for the single task:

| Option | Description | Type | Is required? | Default value |
| --- | --- | --- | --- | --- |
| `name` | Name of the single task | `string` | yes |  |
| `description` | Description of the single task | `string` | no | `""` |
| `is_async` | Marker for run the single task in async mode | `boolean` | no | `false` |
| `is_sudo` | Marker for run the single task by the sudo user | `boolean` | no | `false` |
| `exec` | List with strings (command and arguments) to execute for the single task | `list` | yes |  |