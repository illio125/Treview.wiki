# 프로젝트 생성

## 프로젝트 생성 
* rails new Treview --database=postgresql --skip-turbolinks
* cd Treview
* rake db:create
* rails g scaffold dummy name
* rake db:migrate
* rails s  
주1. http://localhost:3000/dummies 동작 확인

## Git Repo
* git init
* git remote add origin https://github.com/illio125/Treview.git
* git add -A
* git commit -m 'Initialize the Repo'
* git push -u origin master

## Setup for Testing and Debugging
* Gemfile  
`group :development, :test do  
  gem 'byebug'  
  gem 'pry-byebug'  
end`
