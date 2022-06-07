## Commands

### Start command

Run a task called taskname.

```vim
:TaskRun taskname
```

### Variables

```vim
" Configure your global task file directory
" Default: '~/.vim' for vim and '~/.config/nvim' for nvim
g:Tasks_GlobalPath

" Markers used to detect the project root directory
" Default: ['.project', '.root', '.git', '.hg', '.svn']
g:Tasks_RootMarkers

" Global task json file name
" Default: 'tasks.json'
g:Tasks_GlobalTasksName

" Local task json file name
" Default: '.tasks.json'
g:Tasks_LocalTasksName

" Whether to list tasks using LeaderF
" Default: 0
g:Tasks_UsingLeaderF
```