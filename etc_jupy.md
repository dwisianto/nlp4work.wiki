

- no password
```
(bs38gensim43a) dwyk@dwyk16 ~> jupyter notebook --generate-config
Writing default config to: /Users/dwyk/.jupyter/jupyter_notebook_config.py
```
- emacs -nw ~/.jupyter/jupyter_notebook_config.py
```
 c.NotebookApp.token = ''
 c.NotebookApp.password = u''
 c.NotebookApp.open_browser = True
 c.NotebookApp.ip = 'localhost'
```
