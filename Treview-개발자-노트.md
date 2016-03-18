# 프로젝트 생성 
* rails new Treview --database=postgresql --skip-turbolinks
* cd Treview
* rake db:create
* rails g scaffold dummy name
* rake db:migrate
* rails s  
주1. http://localhost:3000/dummies 동작 확인

# Git Repo
* git init
* git remote add origin <https://github.com/illio125/Treview.git>
* git add -A
* git commit -m 'Initialize the Repo'
* git push -u origin master
* git config --local credential.helper cache  
주1. git push시 username, password를 매번 입력하기 귀찮을 때 cache에 저장하는 방법

# Setup for Testing and Debugging
## Gemfile
```
group :development, :test do
  gem 'byebug'
  gem 'pry-byebug'
end

group :development, :test do
  gem 'factory_girl_rails'
  gem 'minitest-rails-capybara'
  gem 'mocha', require: false
  gem 'hirb'
end
```
## test/test_helper.rb
```
require 'minitest/rails/capybara'
require 'mocha/mini_test'
```

# Bootstrap 설치
## Gemfile
```
gem 'compass-rails'
gem 'bootstrap-sass', '~> 3.3.3'
gem 'jquery-ui-rails'

source 'https://rails-assets.org' do
  gem 'rails-assets-jasny-bootstrap'
end
```

## app/assets/javascripts/application.js
```
//= require jquery
//= require jquery_ujs
//= require jquery-ui
//= require bootstrap-sprockets
//= require jasny-bootstrap

//= require_tree .
```
