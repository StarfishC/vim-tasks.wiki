## Features

- [ ] support terminal
- [ ] support quickfix
- [x] support parallel/sequent/continuous tasks (Now available only to floaterm)
- [x] support [vim-floaterm][1]
- [x] support [LeaderF][2]

## Instruction

VSCode uses a `.vscode/tasks.json` file to define project specific tasks. Similar, Tasksystem uses a `.tasks.json` file in your project folders for local tasks and uses `~/.vim/tasks.json` for vim( or `~/.config/nvim/tasks.json` for neovim) to define global tasks for generic projects.

## Installtion

For [vim-plug][3]

```vim
Plug 'caoshenghui/tasksystem'
Plug 'voldikss/vim-floaterm'
```

in your `.vimrc` or `init.vim`, then restart (neo)vim and run **`:PlugInstall`**

[1]: https://github.com/voldikss/vim-floaterm 
[2]: https://github.com/Yggdroot/LeaderF
[3]: https://github.com/junegunn/vim-plug