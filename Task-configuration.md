Like VSCode, Tasksystem uses `json` file to configure your tasks.Similarly,you can add comments using `//`,like:

```jsonc
{
  // This is a comment
  "version": "1.0.0"
}
```

`Json` default task name and location:

local: `.tasks.json` in your project root  
global: `tasks.json` in your `~/.vim` for vim and `~/.config/nvim` for nvim

When you change your tasks file,you don't need to restart your (neo)vim.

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
| ${selectedText} (can't support now)| the current selected text in the active file |
| ${cwd} (can't support now)| the task runner's current working directory on startup |
| **${input=xxx}** | If you want to input something in vim, xxx is input tips|

## Options

> **Tasksystem** can support mostly VSCode's options for `tasks.json`, you can learn more through [VSCode's tasks][1] and [Schema for tasks.json][2]

Schema for Tasksystem's `tasks.json`:

```jsonc
interface TaskConfiguration extends BaseTaskConfiguration {
  /**
   * The configuration's version number
   * can be ommitted
   */
  version: '1.0.0';
}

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
   * The command to be executed
   * Defaults to ''
   */
  command: string;

  /**
   * The arguments passed to the command
   * Defaults to []
   */
  args?: string[];

  /**
   * Which buffer to write
   * Defaults to 'none'
   * Valid options: ['none', 'all', 'current']
   * - 'none': not save any buffer
   * - 'all': write all changed buffers
   * - 'current': only write current buffer
   */
  save?: string

  /**
   * The command options used when the command is executed
   */
  options?: CommandOptions;  see "interface CommandOptions" for details

  /**
   * The presentation options
   */
  presentation?: PresentationOptions; see "interface PresentationOptions" for details

  /**
   * The configuration of the available tasks
   */
  tasks?: TaskDescription[]; see "interface TaskDescription" for details
}

export interface CommandOptions {
  /**
   * The current working directory of the executed program or shell
   * Defaults to "${workspaceFolder}"
   */
  cwd?: string;

  /**
   * Configuration of the shell when task type is 'floaterm' or 'shell'
   */
  shell: {
    /**
     * The shell to use
     * Defaults to $shell
     */
    executable: string;

    /**
     * The arguments to be passed to the shell executable to run in command mode
     * (e.g ['-c'] for bash or ['/S', '/C'] for cmd.exe)
     */
    args?: string[];
  }
}

export interface PresentationOptions {
  /**
   * Controls whether the task output is reveal in the user interface
   * Defaults to "always"
   * Valid options: ["silent", "always"]
   * - "silent": not show in the user interface
   * - "always": always show
   */
  reveal?: string;

  /**
   * Controls whether the panel showing the task output is taking focus
   * Note: can't work correctly in vim popup windows(E994)
   * Defaults to true
   */
  focus?: boolean;

  /**
   * Controls how the task panel is used
   * Defaults to "new"
   * Valid: ["new", "shared", "dedicated"]
   * - "new": every task execution will open a new panel
   * - "shared": a panel shares between tasks, if the panel is not existed, a new panel will be created
   * - "dedicated": the task panel is used for this task only
   */
  panel?: string;
}

export interface TaskDescription {
  /**
   * The task's name
   */
  label: string;

  /**
   * These following options correspond to the options of "interface BaseTaskConfiguration"
   * Only works for this task if you set these options
   */
  type: string;
  command: string;
  args?: string[];
  save?: string;
  options?: CommandOptions;
  presentation?: PresentationOptions;

  /**
   * Compose tasks out of simpler tasks
   * Defaults to []
   */
  dependsOn?: string[];

  /**
   * Order of this task execution
   * Defaults to "preLaunch"
   * Valid options: ["preLaunch", "postLaunch"]
   * - "preLaunch": the task will be executed after `dependsOn`
   * - "postLaunch": the task will be executed before `dependsOn`
   */
  dependsType?: string;

  /**
   * Execute 'dependsOn' mode
   * Defaults to 'parallel'
   * Valid options: ["parallel", "sequent", "continuous"]
   * - "parallel": these tasks can be executed in parallel
   * - "sequent": these tasks can be executed in sequent
         e.g, ["ls", "pwd"] "ls" will be executed firstly, no matter whether the task is successful or not,
              and "pwd" will be executed secondly
   * - "continuous": these tasks can be executed in continuous
         e.g, ["rm xxx", "ls"] "rm xxx" will be executed firstly, if execution failed,
              the next command "ls" will not be exectue, like "rm xxx && ls " in your shell
   */
  dependsOrder?: string;

  /**
   * The task only works specific filetype, works on all filetype by default
   * You can reconfigure `task` options expect "label","filetype"
   * e.g, {"cpp": {"command": "g++", "args": [], "python": {"command": "python3"}}
   * See README.md 'Examples' for details
   */
  filetype?:{}tasks;
}
```

## Examples

> Note: This example require [vim-floaterm][3], you can learn more from [extensions vim-floaterm][4]

```jsonc
{
  "version": "1.0.0",
  "type": "floaterm",
  "options": {
    "cwd": "${fileWorkspaceFolder}"
  },
  "presentation": {
    "panel": "shared"
  },
  "tasks": [
    {
      "label": "quick-run",
      "type": "floaterm",
      "save": "current",
      "options": {
        "position": "bottomright",
        "autoclose": 0
      },
      "presentation": {
        "focus": 0,
        "panel": "shared"
      },
      "filetype": {
        "python": {
          "command": "python3",
          "args": ["${file}"]
        },
        "cpp": {
          "command": "clang++",
          "args": [
            "${file}",
            "-std=c++11",
            "-o",
            "${fileWorkspaceFolder}${pathSeparator}a.out"
          ],
          "dependsOn": ["execute"],
          "dependsType": "postLaunch",
          "dependsOrder": "sequent"
        },
        "vim": {
          "command": "so ${file}",
          "type": "ex"
        },
        "markdown": {
          "command": "MarkdownPreviewToggle",
          "type": "ex"
        }
      }
    },
    {
      "label": "execute",
      "command": "time",
      "args": ["${fileWorkspaceFolder}${pathSeparator}a.out"]
    },
    {
      "label": "project-build",
      "command": "rm build -r;mkdir build && cd build && cmake",
      "args": ["-DECMAKE_EXPORT_COMPILE_COMMANDS=1", ".."]
    },
    {
      "label": "project-cmake",
      "command": "cmake",
      "args": ["--build", "build"]
    },
    {
      "label": "project-run",
      "command": "build${pathSeparator}${workspaceFolderBasename}"
    },
    {
      "label": "project",
      "dependsOrder": "sequent",
      "dependsOn": ["project-build", "project-cmake", "project-run"]
    }
  ]
}
```

[1]: https://code.visualstudio.com/docs/editor/tasks
[2]: https://code.visualstudio.com/docs/editor/tasks-appendix
[3]: https://github.com/voldikss/vim-floaterm
[4]: https://github.com/caoshenghui/tasksystem/wiki/Extensions#vim-floaterm