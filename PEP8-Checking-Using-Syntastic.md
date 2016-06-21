Syntastic is a powerful syntax checking plugin. It can check many languages including applescript, c, coffee, cpp, css, cucumber, cuda, docbk, erlang, eruby, fortran, gentoo_metadata, go, haml, haskell, html, javascript, json, less, lua, matlab, perl, php, puppet, python, rst, ruby, sass/scss, sh, tcl, tex, vala, xhtml, xml, xslt, yaml, zpt.
For python, it invokes pyflaks, pylint and flake8. And flake8 can check PEP8.

### Install
You can go to https://github.com/scrooloose/syntastic and follow the instruction there. It needs you install another plugin "pathogen" for managing VIM plugins. If you do not want to install "pathogen". Follow the steps here.
* Download the [syntastic.zip](http://www.vim.org/scripts/script.php?script_id=2736)    
* Copy syntastic.zip to your /.vim or $VIMRUNTIME    
* Run the commands as follows      
    _$ cd ~/.vim_    
    _$ unzip syntastic.zip_     
    _$ sudo yum install pylint pyflakes_     
    _$ sudo easy_install flake8

### Configurations
Syntastic can perform checking when file is opened, saved or closed. However, I do not like this behavior. I disable the automatic check, then map F5 to activate the syntax checking.
Add the following lines to your /.vimrc

    let g:syntastic_mode_map = { 'mode': 'passive',     
                              \ 'active_filetypes': [],     
                              \ 'passive_filetypes': [] } 
    let g:syntastic_auto_loc_list=1     
    nnoremap <silent> <F5> :SyntasticCheck<CR>    



In the latest version of flake8 and pep8 checking tools, the rules are very strict. If the project you working in applies a less strict rule set, you can ignore some rules not needed, create a file in ~/.config/pep8 and input the text as follow.

    [pep8]
    ignore=E121,E122,E123,E124,E125,E126,E127,E128,E241 


### Running Syntastic
Just press F5, then all the errors will be marked, and a error list box will appear, showing the errors and the reasons. You can select a specific error in the box and press ENTER to jump to the error.
Here are a few commands taken from Syntastic's documentation.    
    

> **:Errors**   

_When errors have been detected, use this command to pop up the |**location-list**|_
_and display the error messages._


> **:SyntasticCheck**    


_Manually cause a syntax check to be done. Useful in passive mode, or if the current filetype is set to passive._    
See |**syntastic_mode_map**| for more info.


#### [There is a screenshot.](http://picpaste.com/SyntasticScreenshot-f6GDXlfA.png)
![SyntasticScreenshot.png](http://vdisk.weibo.com/share/embedImage?file=znAItjAYlk3g_)
![Syntastic](http://picpaste.com/pics/SyntasticScreenshot-f6GDXlfA.1389075771.png)

To move cursor to the bottom box, press "CTRL+W" then press "j" or down arrow key, this means "move to the window downwards".
Locate the cursor to a problem in the bottom box, then press "ENTER" to jump to the problem in the upper window.