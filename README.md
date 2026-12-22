PS C:\Users\abesadze.luka1\Desktop\proeqti> git init
Reinitialized existing Git repository in C:/Users/abesadze.luka1/Desktop/proeqti/.git/
PS C:\Users\abesadze.luka1\Desktop\proeqti> git config --global user.name "Luka Abesadze"
PS C:\Users\abesadze.luka1\Desktop\proeqti> git add .
PS C:\Users\abesadze.luka1\Desktop\proeqti> git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

PS C:\Users\abesadze.luka1\Desktop\proeqti> git commit -m "created basic website"
[master (root-commit) 2f7ada6] created basic website
 1 file changed, 27 insertions(+)
 create mode 100644 index.html
PS C:\Users\abesadze.luka1\Desktop\proeqti> git remote add origin https://github.com/yoosup89-rgb/Gamocda1.git
PS C:\Users\abesadze.luka1\Desktop\proeqti> git branch 
* master
PS C:\Users\abesadze.luka1\Desktop\proeqti> git push -u origin master
remote: Permission to yoosup89-rgb/Gamocda1.git denied to lukaabesadze33-jpg.
fatal: unable to access 'https://github.com/yoosup89-rgb/Gamocda1.git/': The requested URL returned error: 403
PS C:\Users\abesadze.luka1\Desktop\proeqti> git remote add origin https://github.com/lukaabesadze33-jpg/gamocda-1.git
error: remote origin already exists.
PS C:\Users\abesadze.luka1\Desktop\proeqti> git push -u origin master
remote: Permission to yoosup89-rgb/Gamocda1.git denied to lukaabesadze33-jpg.
fatal: unable to access 'https://github.com/yoosup89-rgb/Gamocda1.git/': The requested URL returned error: 403
PS C:\Users\abesadze.luka1\Desktop\proeqti> git remote remove origin
PS C:\Users\abesadze.luka1\Desktop\proeqti> git remote add origin https://github.com/lukaabesadze33-jpg/gamocda-1.git
PS C:\Users\abesadze.luka1\Desktop\proeqti> git push -u origin master
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 475 bytes | 475.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/lukaabesadze33-jpg/gamocda-1.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\abesadze.luka1\Desktop\proeqti> 