## Commands

### Start command

Run a task called taskname.

```vim
:Tasksystem taskname
```

### Variables

```vim
" Configure your global task file directory
" Default: '~/.vim' for vim and '~/.config/nvim' for nvim
g:tasksystem_globalPath

" Markers used to detect the project root directory
" Default: ['.project', '.root', '.git', '.hg', '.svn']
g:tasksystem_rootMarkers

" Global task json file name
" Default: 'tasks.json'
g:tasksystem_globalTasksName

" Local task json file name
" Default: '.tasks.json'
g:tasksystem_localTasksName

" Whether to list tasks using LeaderF
" Default: 0
g:tasksystem_usingLeaderF
```