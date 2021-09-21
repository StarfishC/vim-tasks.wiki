## [vim-floaterm][1]

Run your task using **vim-floaterm**.If you want to use floaterm's options you can put these options to json's `options`.If you don't set floaterm's options in tasks.json, when you start a task, it's settings depend on [vim-floaterm options][2]

**Example:**

```jsonc
{
  "type": "floaterm",
  "command": "python3",
  "args": ["${file}"],
  "options": {
    "cwd": "${workspaceFolder}",
    "autoclose": 0,
    "wintype": "float",
    "name": "123",
    "silent": 0,
    "width": 0.5,
    "height": 0.5,
    "title": "test",
    "position": "center"
   },
   "presentation": {
     // when `panel='shared'`, it will reuse floaterm's windows next
     "panel": "shared",
     // if you omit `options['silent']`, `reveal` will decide whether silent
     "reveal": "silent",
   }
}
```

**Command:**

If `panel != 'shared'`, **`:Tasksystem[!] taskname`** will start by **`:FloatermNew[!]`**  
If `panel = 'shared'` then it uses **`:FloatermNew!`** to create a terminal so that it can be reused again

## [LeaderF][3]

If you want to list tasks using **LeaderF**, you need configure the following option in your `vimrc`(or `init.vim`)

```vim
let g:tasksystem_usingLeaderF = 1
```

Using  **`:LeaderfTask`** or **`:Leaderf --nowrap task`** to start

> Note: If you have defined `:LeaderfTask`, the above command will not take effect.

Maybe you can set shortcut: 

```vim
noremap <leader>fr :Leaderf --nowrap task<CR>
``` 

![LeaderfTask][4]

## Customize your runner

Tasksystem can support you to customize your own runner, e.g:floaterm

```vim
let g:tasksystem_extensionsRunner = get(g:, 'tasksystem_extensionsRunner', {})
let g:tasksystem_extensionsRunner.floaterm = function('Myrunner')

function! Myrunner(bang, opts) abort
    " a:bang is v:true or v:false
    " a:opts is a dict
endfunction
```

`a:opts` have the necessary options for a task, see the `TaskDescription` of [Task Options](https://github.com/caoshenghui/tasksystem/wiki/Task-configuration#Options).Example:

```jsonc
{
  "label": "quick-run::python",
  "type": "floaterm",
  "save": "current",
  "command": "python3",
  "args": ["/home/ubuntu/code/2.py"],
  "options": {
    "shell": { "args": [], "executable": "/usr/bin/zsh" },
    "cwd": "/home/ubuntu/code",
    "autoclose": 0,
    "position": "bottomright"
  },
  "presentation": {
    "focus": 0,
    "panel": "shared",
    "echo": false,
    "reveal": "always"
  },
  "dependsOrder": "parallel",
  "dependsOn": ["quick-run::python"],
  "dependsType": "preLaunch"
}
```

> Note: all predefinedvars has been replaced corresponding contents.

[1]: https://github.com/voldikss/vim-floaterm
[2]: https://github.com/voldikss/vim-floaterm#options
[3]: https://github.com/Yggdroot/LeaderF
[4]: https://user-images.githubusercontent.com/49725192/123509429-0dd75e00-d6a8-11eb-82cb-ba7cfbf90212.png