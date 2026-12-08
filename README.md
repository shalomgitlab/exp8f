
mkdir LibraryManagement
cd LibraryManagement

git init

vi student.txt

# Press i and type:
# Library Management System

# Press Esc and type :wq

git add student.txt
git commit -m "Initial project creation"

vi student.txt

# Press i and add:
# Book Registration Module

# Press Esc and type :wq

git add student.txt
git commit -m "Added book registration"

vi student.txt

# Press i and add:
# Book Search Module

# Press Esc and type :wq

git add student.txt
git commit -m "Added book search"

vi student.txt

# Press i and add:
# Book Issue Module

# Press Esc and type :wq

git add student.txt
git commit -m "Added book issue"

vi student.txt

# Press i and add:
# Book Return Module

# Press Esc and type :wq

git add student.txt
git commit -m "Added book return"

# Display three most recent commits
git log -3 --oneline

# Connect to GitHub
git remote add origin https://github.com/USERNAME/LibraryManagement.git

# Push to GitHub
git push origin master
