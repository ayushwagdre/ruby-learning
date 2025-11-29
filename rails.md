# MODULE 2 — Rails Basics (Your First Web App)

This module explains Ruby on Rails fundamentals in **deep, clear Hinglish** with a production-level understanding.

---

# ## 2.1 Introduction to Rails

Ruby on Rails ek **full-stack web framework** hai jiska focus hai speed, developer productivity, aur maintainability.

### **Rails Philosophy:**

* **Convention over Configuration** (Rails aapko setup ke liye ready conventions deta hai)
* **DRY (Don’t Repeat Yourself)**
* **Full MVC Architecture**
* **Huge Ecosystem** (ActiveRecord, ActionMailer, ActiveJob, ActiveStorage)

### **Rails Kya Provide Karta Hai?**

* Routing system
* Controllers (HTTP handling)
* Models (database ORM)
* Views (templates)
* Mailers
* Background Jobs
* Asset pipeline / Webpacker
* Testing framework

Rails = **Backend + Frontend + Database integration all-in-one.**

---

# ## MVC Architecture (DEEP EXPLANATION)

Rails ka core structure **MVC** par based hai.

## ### 1. Model (M)

Model = Database layer.

* Represents **database tables**
* Written as Ruby classes
* Uses **ActiveRecord ORM**
* Handles validations, associations, callbacks
* Handles business logic

**Example:**

```ruby
class User < ApplicationRecord
  validates :name, presence: true
  has_many :posts
end
```

**Responsibilities:**

* Data fetch karna (`User.find`, `User.where`)
* Associations handle karna (has_many, belongs_to)
* Validations
* Database transactions

---

## ### 2. View (V)

View = Frontend template (HTML, ERB, partials).

Example:

```erb
<h1>Welcome <%= @user.name %></h1>
```

**Responsibilities:**

* Data ko user ko show karna
* Templates organize karna
* Partials reuse karna
* Frontend formatting

Rails me commonly ERB, HAML, SLIM use hota hai.

---

## ### 3. Controller (C)

Controller browser ka request handle karta hai.

Example:

```ruby
class UsersController < ApplicationController
  def show
    @user = User.find(params[:id])
  end
end
```

**Responsibilities:**

* Requests receive karna
* Model se data fetch karna
* Proper View render karna
* Redirects, parameters, sessions handle karna

Controller is the **brain** between Model & View.

---

# ## Rails Folder Structure (DEEP DIVE)

A standard rails project:

```
app/
  models/
  controllers/
  views/
  helpers/
  jobs/
  mailers/
  channels/
config/
db/
public/
log/
bin/
vendor/
Gemfile
Rakefile
```

### ### 🔹 app/models

Database tables ke Ruby objects.

* Business logic
  dan
* Validations
* Associations
* ActiveRecord ORM

### ### 🔹 app/controllers

HTTP logic.

* Params handle karta hai
* Models call karta hai
* View render karta hai
* Redirects handle karta hai

### ### 🔹 app/views

Frontend.

* HTML templates
* Partials
* Layouts

### ### 🔹 config/

* Routes (`routes.rb`)
* Application configs
* Database configs (`database.yml`)

### ### 🔹 db/

* Migrations
* Schema
* Seeds

### ### 🔹 Gemfile

App dependencies.

---

# ## Rails Console (DEEP USE-CASES)

Rails console = **live backend playground**.

Command:

```
rails console
```

### What You Can Do in Rails Console:

* Query data:

```ruby
User.first
User.where(active: true)
```

* Create data:

```ruby
User.create(name: "Ayush", email: "a@mail.com")
```

* Debug code:

```ruby
u = User.first
u.methods
```

* Check associations:

```ruby
User.first.posts
```

* Test validations & callbacks
* Test business logic

Rails devs daily console use karte hain — debugging ke liye fastest tool.

---

# ## Rails Tasks (rake / rails tasks)

Rails 5+ se `rake` tasks mostly `rails` command ke andar aa gaye.

All tasks list karo:

```
rails -T
```

### Common tasks:

| Command             | Use                       |
| ------------------- | ------------------------- |
| `rails db:migrate`  | Run migrations            |
| `rails db:rollback` | Last migration undo       |
| `rails db:seed`     | Seed default data         |
| `rails routes`      | Show all routes           |
| `rails server`      | Start web server          |
| `rails console`     | Open console              |
| `rails generate`    | Generate model/controller |
| `rails log:clear`   | Clear logs                |

### Rakefile kya karta hai?

* Custom tasks define karne ka entry point.
* Background jobs/cleanup scripts define karne ke liye best.

---

# ## Summary

* Rails = full-stack framework with MVC.
* Controllers → requests handle karte hain.
* Models → database logic + ActiveRecord.
* Views → frontend templates.
* Rails console = real-time debugging.
* Rails tasks = DB & system utilities.

---


# 2.2 Creating a Rails Project — Deep Hinglish Notes (MD File)

Yeh section batata hai kaise aap apna pehla Rails project create, run aur manage karte ho. Saath me Gemfile aur Bundler ka complete explanation.

---

## ✅ 1. Create a New Rails Project

Rails project banane ka main command:

```bash
rails new my_app

rails new myapp --api
rails new myapp --css=tailwind
rails new myapp --database=postgresql
rails new myapp --skip-test

```

Is command se Rails automatically:

* Full folder structure banata hai
* Gemfile create karta hai
* Bundler se gems install karta hai
* Config files set karta hai
* Project ko ready-to-run state me laa deta hai

### PostgreSQL ke saath project:

```bash
rails new blog_app -d postgresql
```

### Tests skip karne ke liye:

```bash
rails new test_app --skip-test
```

### API-only project:

```bash
rails new api_app --api
```

---

## ✅ 2. Rails Server Start Karna

Project folder me jao:

```bash
cd my_app
```

Server run:

```bash
rails server
```

Short command:

```bash
rails s
```

Default port: **3000**

Browser me open karo:

```
http://localhost:3000
```

---

## ✅ 3. Rails Console (`rails console`)

Rails console ek **live backend playground** hai.

Start:

```bash
rails console
```

Short:

```bash
rails c
```

### Console Use Cases:

```ruby
User.first
User.create(name: "Ayush")
u = User.find(1)
u.update(active: true)
```

Console se aap:

* Queries test kar sakte ho
* Validations check kar sakte ho
* Associations inspect kar sakte ho
* Ruby/Rails code experiment kar sakte ho

---

## ✅ 4. Rails Routes (`rails routes`)

Rails app ke saare routes dekhne ke liye:

```bash
rails routes
```

Short command:

```bash
rails r
```

### Example Routes Table:

| Verb | URI        | Controller#Action |
| ---- | ---------- | ----------------- |
| GET  | /users     | users#index       |
| POST | /users     | users#create      |
| GET  | /users/:id | users#show        |

Routes file location:

```
config/routes.rb
```

Example:

```ruby
Rails.application.routes.draw do
  resources :users
  get 'login', to: 'sessions#new'
end
```

---

## ✅ 5. Gemfile & Bundler

Rails project ka heart — **Gemfile**.

Gemfile me likha hota hai ki app ko konse gems chahiye.

### Typical Gemfile:

```ruby
source "https://rubygems.org"

gem "rails", "~> 7.0"
gem "pg"
gem "puma"

group :development, :test do
  gem "pry"
end
```

---

## 🔧 Bundler

Bundler gems ko install aur manage karta hai.

Install sari dependencies:

```bash
bundle install
```

Bundler karta kya hai?

* Gems download karta hai
* Dependency conflicts resolve karta hai
* `Gemfile.lock` generate karta hai

---

## 🔒 Gemfile.lock

`Gemfile.lock` me **exact gem versions** store hoti hain.

### Why Important?

* Same versions dev + production me
* Team members same gems use karte hain
* No version mismatch
* Stable deployment & CI/CD

---

## 🚀 `bundle exec` (Very Important)

Commands correct gem versions ke sath run karne ke liye:

```bash
bundle exec rails s
bundle exec rails db:migrate
```

Yeh ensure karta hai ki:

* Rails sirf Gemfile ke gems use kare
* System-wide gems accidentally use na ho

---

## 🎯 Final Summary

* `rails new` → fresh project create karta hai
* `rails server` → app run karta hai
* `rails console` → backend debugging tool
* `rails routes` → show all routes
* **Gemfile** = gems list
* **Bundler** = gem manager
* **Gemfile.lock** = exact versions locked

---
# ⭐ Rails App Directory Structure (Explained Simply)

Below is a clear, direct explanation of each folder from your Rails 7+ application structure (including the extra `.kamal` folder for deployment).

---

## 📁 1. `.kamal/`

**Purpose:** Deployment config for Kamal (Docker-based deploy tool)
**When you use it:** When deploying your app to a VPS/server.

### Contains:
- `deploy.yml` → main deploy configuration
- `accessories/` → Redis/Postgres/etc configs
- `hooks/` → scripts before/after deploy

---

## 📁 2. `app/`

**Purpose:** This is your actual application code.

### Inside it:

#### ➤ `app/controllers/`
Handles requests, business logic entry point.

#### ➤ `app/models/`
Database models (ActiveRecord classes).

#### ➤ `app/views/`
HTML/ERB templates rendered to users.

#### ➤ `app/jobs/`
Background jobs (ActiveJob, Sidekiq, etc).

#### ➤ `app/helpers/`
View helpers.

#### ➤ `app/assets/`
JS, CSS, images for the asset pipeline.

#### ➤ `app/javascript/`
Used with importmaps, esbuild, Webpacker, etc.

#### ➤ `app/mailers/`
Email sending classes.

#### ➤ `app/channels/`
ActionCable WebSockets.

---

## 📁 3. `bin/`

Small executables used to run Rails commands.

Examples:
- `bin/rails`
- `bin/rake`
- `bin/setup`

---

## 📁 4. `config/`

All configuration of your Rails application.

### Important files:
- `routes.rb` → routes
- `database.yml` → DB config
- `storage.yml` → Active Storage
- `environments/production.rb` → production settings
- `credentials.yml.enc` → encrypted secrets

---

## 📁 5. `db/`

Database-related files.

- `schema.rb` or `structure.sql` → database schema
- `migrate/` → migration files
- `seeds.rb` → seed data

---

## 📁 6. `lib/`

Custom modules, classes, tasks.

You put your:
- service objects
- reusable helpers
- custom scripts

---

## 📁 7. `log/`

Logs for:
- development
- production
- background jobs

Rails writes your logs here.

---

## 📁 8. `public/`

Static files served directly by the server.

Contains:
- `404.html`, `500.html`
- compiled assets (if using asset pipeline)

---

## 📁 9. `script/`

Legacy folder (Rails 3/4 era).
Rarely used now.

---

## 📁 10. `storage/`

Active Storage uploaded files (local dev only).
Production should use cloud storage (S3, GCS, etc).

---

## 📁 11. `test/`

For Minitest tests
(If using RSpec, you'll have a `spec/` folder instead).

---

## 📁 12. `tmp/`

Temporary files:
- cache
- pid files
- session data

Rails manages this automatically.

---

## 📁 13. `vendor/`

Third-party code that isn’t installed via Bundler.
Usually empty in Rails 7.

---

# 🗂️ Other Important Root-Level Files

### 📄 `Dockerfile`
Defines how your Docker image for the Rails app is built.

### 📄 `.gitignore`
Files to ignore in Git.

### 📄 `.gitattributes`
Git settings.

### 📄 `.dockerignore`
Files Docker should ignore when building.

### 📄 `Gemfile` & `Gemfile.lock`
List of Gems your app needs.

### 📄 `README.md`
Project documentation.

### 📄 `.ruby-version`
Defines Ruby version (for rbenv, asdf, etc).

### 📄 `Rakefile`
Defines rake tasks.

---

# ⭐ Summary (One Line Each)

| Folder    | Purpose                          |
|-----------|----------------------------------|
| `.kamal/` | Deployment config for Kamal      |
| `app/`    | Your application code (MVC)      |
| `bin/`    | Executables for running Rails    |
| `config/` | App configuration                |
| `db/`     | Migrations + schema              |
| `lib/`    | Custom utilities & modules       |
| `log/`    | Application logs                 |
| `public/` | Static public files              |
| `script/` | Legacy scripts                   |
| `storage/`| ActiveStorage local files        |
| `test/`   | Tests                            |
| `tmp/`    | Temp files                       |
| `vendor/` | Third-party code                 |

---

If you want, I can also provide:
✔ Request cycle explanation (Router → Controller → Model → View)
✔ Kamal deploy flow diagram
✔ MD file for `.kamal` folder only
✔ Full deployment guide (Rails + Kamal + VPS)

Just tell me!
