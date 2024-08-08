# Mappings 


## Navegation 
```lua
-- chance tab
map('n', '<C-l>', ':BufferNext<CR>', opts)   
map('n', '<C-h>', ':BufferPrevious<CR>', opts)
map('n', '<C-w>', ':BufferClose<CR>',opts)
-- Open new Tab
map('n', '<C-n>', ':tabnew<CR>',opts)
```

## Utilities

```lua
-- Copy all simulate: Ctrl-a
map('n', '<C-a>', '<Esc>ggVG<CR>', opts)
-- Similate Ctrl-c
map('v', '<C-c>', '"+y', { noremap = true })

-- Open Alpha Dashborad
map('n', '<C-z>', ':Alpha<CR>', opts)

```