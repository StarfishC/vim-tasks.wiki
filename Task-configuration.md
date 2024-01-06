Like VSCode, Tasksystem uses `json` file to configure your tasks.Similarly,you can add comments using `//`,like:

```jsonc
{
  // This is a comment
  "version": "1.0.0"
}
```

`Json` default task name and location:

local: `.tasks.json` in your project root  
global: `tasks.json` in your `~/.vim`

When you change your tasks file,you don't need to restart your vim.

## Predefinedvars

Predefinedvars like VSCode

| Name | Description |
| ---- | ----------- |
| **${workspaceFolder}** |  the path of the folder opened in (Neo)Vim|
| **${workspaceFolderBasename}**| the name of the folder opened in (Neo)Vim without any slashes (/) |
| **${file}** | the current opened file |
| **${fileWorkspaceFolder}** | the current opened file's workspace folder |
| **${relativeFile}** | the current opened file relative to workspaceFolder |
| **${relativeFileDirname}** | the current opened file's dirname relative to workspaceFolder |
| **${fileBasename}** | the current opened file's basename |
| **${fileBasenameNoExtension}** | the current opened file's basename with no file extension |
| **${fileDirname}** | the current opened file's dirname |
| **${fileExtname}** | the current opened file's extension |
| **${lineNumber}** | the current selected line number in the active file |
| **${cword}** | the word under the cursor |
| ${selectedText} (not supported now)| the current selected text in the active file |
| ${cwd} (not supported now)| the task runner's current working directory on startup |
| **${input=xxx}** | If you want to input something in vim, xxx is input tips|

## Options

> **Tasks** can support mostly VSCode's options for `tasks.json`, you can learn more through [VSCode's tasks][1] and [Schema for tasks.json][2]

The difference between VSCode and vim `tasks.json`:

```jsonc
interface BaseTaskConfiguration {
  /**
   * The type of a custom task. Tasks of type "shell" are executed
   * Defaults to 'floaterm'
   * Valid options: ['floaterm', 'terminal', 'ex']
   * - 'floaterm': execute your task in $shell using vim-floaterm
   * - 'terminal': execute your task in $shell using vim's terminal (can't be available now)
   * - 'ex': execute your task in vim's cmdline (ex mode)
   */
  type: string;
  
 /**
  * The extra options of "type", vim-tasks only
  * For example, "type" = "floaterm", "typeOptions": {"positoon": "center"}
  */
  typeOptions: {} 
}
```

[1]: https://code.visualstudio.com/docs/editor/tasks
[2]: https://code.visualstudio.com/docs/editor/tasks-appendix
[3]: https://github.com/voldikss/vim-floaterm
[4]: https://github.com/caoshenghui/tasksystem/wiki/Extensions#vim-floaterm