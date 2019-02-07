## .vimrc

    filetype off

    set rtp+=~/.vim/bundle/Vundle.vim
    call vundle#begin()

    Plugin 'VundleVim/Vundle.vim'
    Plugin 'vim-airline/vim-airline'
    Plugin 'scrooloose/nerdtree'
    Plugin 'airblade/vim-gitgutter'
    Plugin 'tpope/vim-fugitive'
    Plugin 'scrooloose/syntastic'
    Plugin 'ctrlpvim/ctrlp.vim'
    Plugin 'nanotech/jellybeans.vim'
    Plugin 'kchmck/vim-coffee-script'


    map <Leader>nt <ESC>:NERDTree<CR>
    color jellybeans

    let g:airline_powerline_fonts = 1

    let g:ctrlp_custom_ignore = {
    \ 'dir':  '\.git$\|public$\|log$\|tmp$\|vendor$',
    \ 'file': '\v\.(exe|so|dll)$'
    \ }

    call vundle#end()

    filetype plugin indent on