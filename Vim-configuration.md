## Commands

### Start command

Run a task called taskname.

```vim
:TaskRun[!] taskname
```

### Variables

```vim
" Configure your global task file directory
" Default: '~/.vim'
g:TasksGlobalPath

" Markers used to detect the project root directory
" Default: ['.project', '.root', '.git', '.hg', '.svn']
g:TasksRootMarkers

" Global task json file name
" Default: 'tasks.json'
g:TasksGlobalTasksName

" Local task json file name
" Default: '.tasks.json'
g:TasksLocalTasksName

" Whether to list tasks using LeaderF
" Default: 0
g:TasksUsingLeaderF
```