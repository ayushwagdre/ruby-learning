# Ruby Fundamentals — Module 1

A complete foundation module designed to prepare you for Ruby on Rails.

---

## 📘 Overview

This module covers all essential Ruby concepts required before learning the Rails framework. It builds understanding of syntax, object-oriented programming, core libraries, and developer tools.

---

# **MODULE 1 — Ruby Fundamentals**

## **1.1 Ruby Basics**

### **What is Ruby?**

* High-level, dynamic, interpreted, object-oriented language.
* Designed for developer happiness and simplicity.

### **IRB & Ruby Files**

* **IRB**: Interactive Ruby shell used for quick testing.
* **Ruby files (.rb)**: Scripts executed using `ruby filename.rb`.

### **Variables & Data Types**

* Types of variables:

  * Local
  * Instance (`@var`)
  * Class (`@@var`)
  * Global (`$var`)
* Core data types:

  * String
  * Integer / Float
  * Boolean
  * Array
  * Hash
  * Symbol (immutable, memory efficient)

### **Strings, Arrays, Hashes, Symbols, Booleans**

#### **String Examples**

```ruby
name = "Ayush"

puts "Hello #{name}"        # interpolation
puts name.upcase            # AYUSH
puts name.reverse           # hsuyA
puts "Length: #{name.length}"

sentence = "ruby is fun"
words = sentence.split      # ["ruby", "is", "fun"]
puts words.inspect

multiline = <<~MSG
  This is
  multi-line text.
MSG
```

* **Arrays**: Ordered list of values
```
# Creating an array
numbers = [10, 20, 30, 40]

# Accessing
puts numbers[0]    # 10
puts numbers[-1]   # 40

# Adding
numbers << 50
numbers.push(60)

# Removing
numbers.delete(30)
numbers.pop

# Looping
numbers.each do |n|
  puts "Number: #{n}"
end

# Transform
doubles = numbers.map { |n| n * 2 }
puts doubles.inspect

```
* **Hashes**: Key-value pairs
```
person = {
  name: "Ayush",
  age: 25,
  city: "Mumbai"
}

# Access values
puts person[:name]
puts person[:city]

# Add new key-value
person[:skills] = ["Ruby", "Go"]

# Loop through hash
person.each do |key, value|
  puts "#{key}: #{value}"
end

# Check keys
puts person.key?(:age)       # true
puts person.has_value?("Ayush")  # true

# Convert to array
p person.to_a

# Remove a key
person.delete(:city)

```
* **Symbols**: Immutable identifiers `:name`

* **Booleans**: `true`, `false`, and `nil`

### **Input / Output**

* Print: `puts`, `print`
* Input: `gets`

---

## **1.2 Flow Control**

### **Conditional Statements**

* `if / elsif / else`
* Inline conditionals: `puts "OK" if ready`
```
# Single program showing all conditional statements

age = 15
weather = "sunny"
marks = 75

# 1. if / elsif / else
if age > 18
  puts "You are an adult"
elsif age == 18
  puts "You just became an adult"
else
  puts "You are not an adult"
end

# 2. if modifier
puts "It is sunny outside" if weather == "sunny"

# 3. unless
unless age >= 18
  puts "Access denied (under age)"
else
  puts "Access granted"
end

# 4. unless modifier
is_raining = false
puts "Go for a walk" unless is_raining

# 5. case statement
case marks
when 0..40
  puts "Grade: Fail"
when 41..60
  puts "Grade: Pass"
when 61..80
  puts "Grade: Good"
else
  puts "Grade: Excellent"
end

```
### **Loops**

* `each`
* `while`
* `until`
* `times`

```
###############################
# Ruby Loops – Simple Examples
###############################

puts "\n--- WHILE LOOP ---"
i = 0
while i < 3
  puts "i = #{i}"
  i += 1
end

puts "\n--- WHILE MODIFIER ---"
j = 0
begin
  puts "j = #{j}"
  j += 1
end while j < 3


puts "\n--- UNTIL LOOP ---"
a = 0
until a > 3
  puts "a = #{a}"
  a += 1
end

puts "\n--- UNTIL MODIFIER ---"
b = 0
begin
  puts "b = #{b}"
  b += 1
end until b > 3


puts "\n--- FOR LOOP ---"
for k in 1..3
  puts "k = #{k}"
end


puts "\n--- EACH LOOP (Ruby Preferred) ---"
(1..3).each do |n|
  puts "n = #{n}"
end


puts "\n--- BREAK EXAMPLE ---"
(1..5).each do |x|
  break if x == 3
  puts "x = #{x}"
end


puts "\n--- NEXT EXAMPLE ---"
(1..5).each do |x|
  next if x < 3
  puts "x = #{x}"
end


puts "\n--- REDO EXAMPLE (Safe Example) ---"
count = 0
(1..3).each do |x|
  puts "x = #{x}"
  if count < 1
    count += 1
    redo   # repeat same iteration once
  end
end


puts "\n--- RETRY EXAMPLE (Inside rescue) ---"
tries = 0

begin
  tries += 1
  puts "Attempt: #{tries}"
  raise "Error!" if tries < 2
rescue
  retry if tries < 2   # retry only once
end

```

### **Case Statements**

* Cleaner alternative to multiple conditions.

---

## **1.3 Methods**
```
##############################################
# 1. Method with default parameters
##############################################

# Method 'greet' takes one parameter: name
# If no value is passed, it uses "Guest" as default
def greet(name = "Guest")
  puts "Hello #{name}"
end

# Calling greet with a value
greet("Ayush")       # Output: Hello Ayush

# Calling greet without a value → uses default
greet                # Output: Hello Guest


##############################################
# 2. Method with parameters and explicit return
##############################################

# Method 'add' accepts two numbers and returns their sum
def add(a, b)
  return a + b       # return keyword sends value back to caller
end

puts add(5, 3)       # Output: 8


##############################################
# 3. Method with variable number of arguments (*args)
##############################################

# The *items parameter collects unlimited arguments into an array
def info(*items)
  puts "Count: #{items.length}"  # Show how many items passed

  # Loop through items and print each
  items.each do |item|
    puts "Item: #{item}"
  end
end

# Passing 3 values
info "A", "B", "C"


##############################################
# 4. Class method (method that belongs to a class, not object)
##############################################

class User

  # 'self.company' means this method belongs to the class User
  # You do NOT need to create an object to call it
  def self.company
    "Google"
  end
end

# Calling the class method directly using class name
puts User.company   # Output: Google


##############################################
# 5. alias — giving another name to a method
##############################################

# Define a method called old
def old
  puts "This is the OLD method"
end

# Create a new alias 'new' for the method 'old'
alias new old

# Now calling 'new' runs the original 'old' method
new    # Output: This is the OLD method


##############################################
# 6. undef — remove a method definition
##############################################

# Removing the method 'old' from the program
undef old

# After undef, calling 'old' would crash:
# old   # ERROR: undefined method `old'
##############################################

```

### **Method Definitions**

```
def greet
  "Hello!"
end

```

### **Default Arguments**

```
def sum(a = 0, b = 0)
  a + b
end
```

### **Return Values**

* Ruby returns last evaluated expression automatically.
* `return` is optional.

---
### **Ranges**
(1..5)        #==> 1, 2, 3, 4, 5 (included)
(1...5)       #==> 1, 2, 3, 4 (not included)
('a'..'d')    #==> 'a', 'b', 'c', 'd'


## **1.4 Object-Oriented Ruby**


## 1.4 Object-Oriented Ruby — हिंदी में

Ruby एक **pure object-oriented language** है — यानी Ruby में लगभग हर चीज़ एक object है।

---

### 📌 Classes & Objects (क्लास और ऑब्जेक्ट)

#### **Class क्या होती है?**

* Class एक **blueprint / template** होती है।
* Objects इसी blueprint से बनाए जाते हैं।

```ruby
class Person
end

p1 = Person.new   # object
```

#### **Object क्या होता है?**

* Class से बनाया गया instance।
* इसके पास अपना data और behavior होता है।

---

### 📌 Instance Variables (इंस्टेन्स वेरिएबल)

* हर object के लिए अलग value।
* हमेशा `@` से शुरू होते हैं।

```ruby
class Person
  def initialize(name, age)
    @name = name
    @age = age
  end
end
```

---

### 📌 Class Variables (क्लास वेरिएबल)

* Class और उसके सभी objects के बीच shared।
* `@@` से शुरू होते हैं।

```ruby
class Person
  @@count = 0

  def initialize
    @@count += 1
  end
end
```

---

### 📌 Inheritance (इनहेरिटेंस)

एक class दूसरी class की properties और methods inherit कर सकती है।

```ruby
class Animal
  def speak
    "Some sound"
  end
end

class Dog < Animal
end

d = Dog.new
puts d.speak  # Some sound (inherited)
```

---

# Ruby Modules & Mixins — Deep Explanation (HINGLISH)

Ruby me **module** ek toolbox ki tarah hota hai jisme aap methods, constants aur logic store kar sakte ho. Modules ka main purpose hai **code reuse**, **multiple inheritance** jaise behaviour provide karna, aur **namespacing**.

---

## #️⃣ 1. What is a Module? (HINGLISH)

* Methods aur constants ka bundle.
* `module` se object nahi ban sakta.
* Code ko reuse aur organize karne ke liye use hota hai.

❌ No instances
❌ No inheritance
✔ Reusability
✔ Namespacing

---

## #️⃣ 2. Why Modules? (Because Ruby does NOT allow Multiple Inheritance)

Ruby me multiple inheritance allowed nahi:

```ruby
class FlyingCar < Car, Airplane   # ❌ error
```

Toh hum modules use karke multiple behaviour ek hi class me laa sakte hain — isi ko **mixins** kehte hain.

---

## #️⃣ 3. Mixin Basics: include, extend, prepend

| Keyword   | Methods Kisko Milte Hain? | Use Case               |
| --------- | ------------------------- | ---------------------- |
| `include` | instance                  | Object-level behaviour |
| `extend`  | class                     | Class-level behaviour  |
| `prepend` | class but priority upar   | Override before class  |

---

## #️⃣ 4. `include` (Instance-level mixin)

```ruby
module Walkable
  def walk
    "Walking..."
  end
end

class Person
  include Walkable
end

p = Person.new
puts p.walk
```

✔ `walk` object ko mil gaya.

---

## #️⃣ 5. `extend` (Class-level mixin)

```ruby
module Loggable
  def log(msg)
    "[LOG] #{msg}"
  end
end

class App
  extend Loggable
end

puts App.log("Started")
```

✔ Method class ko milta hai.

---

## #️⃣ 6. include vs extend (HINGLISH)

| include            | extend            |
| ------------------ | ----------------- |
| Object methods add | Class methods add |
| `person.walk`      | `App.log`         |

---

## #️⃣ 7. Multiple Modules Mix (Multiple Inheritance ka solution)

```ruby
module Drivable
  def drive
    "Driving..."
  end
end

module Flyable
  def fly
    "Flying..."
  end
end

class SuperCar
  include Drivable
  include Flyable
end
```

✔ Ruby me unlimited modules include kiye ja sakte hain.

---

## #️⃣ 8. Namespacing with Modules

```ruby
module Animals
  class Dog
    def speak
      "Bark!"
    end
  end
end

module Robots
  class Dog
    def speak
      "Beep Bark!"
    end
  end
end
```

✔ Conflicts avoid karne ke liye perfect.

---

## #️⃣ 9. `prepend` — Advanced Behaviour Override

```ruby
module Debug
  def show
    "Debug -> #{super}"
  end
end

class User
  prepend Debug
  def show
    "User Data"
  end
end
```

✔ Module class se pehle call hota hai.

---

## #️⃣ 10. Method Lookup Order (HINGLISH)

Agar class:

```ruby
include A
include B
```

Order:

```
Class → B → A → Parent → Object → Kernel → BasicObject
```

With:

```ruby
prepend A
```

Order:

```
A → Class → Parent → ...
```

---

## #️⃣ 11. Modules in Rails (VERY IMPORTANT)

### ActiveSupport Concerns

```ruby
module Trackable
  extend ActiveSupport::Concern

  included do
    before_save :track_data
  end

  def track_data
    puts "Tracking..."
  end
end

class Order < ApplicationRecord
  include Trackable
end
```

---

## #️⃣ 12. `self.included` Hook (Advanced)

```ruby
module Billing
  def self.included(base)
    base.extend ClassMethods
  end

  module ClassMethods
    def tax_rate
      18
    end
  end
end

class Invoice
  include Billing
end
```

✔ include ke time class methods auto add ho jaate.

---

## #️⃣ 13. When to Use Modules?

✔ Reusable behaviour
✔ Multiple inheritance feel
✔ Namespacing
✔ Shared utilities (e.g. logging)
✔ Rails concerns

---

## #️⃣ 14. When *NOT* to Use Modules

❌ Jab object banana ho
❌ Jab inheritance se kaam ho jayega
❌ Jab shared state maintain karna ho

---

## #️⃣ 15. Cheat Sheet

| Topic     | Meaning                   |
| --------- | ------------------------- |
| Module    | Toolbox of reusable code  |
| include   | Instance methods add      |
| extend    | Class methods add         |
| prepend   | Highest priority override |
| Namespace | Code group karna          |
| Mixin     | Behaviour mix karna       |



---

### 📌 Summary Table (सारांश)

| Concept           | Hindi Meaning           | Explanation                      |
| ----------------- | ----------------------- | -------------------------------- |
| Class             | ढाँचा / नमूना           | Object बनाने की design           |
| Object            | उदाहरण / Instance       | Class से बना object              |
| Instance Variable | Object-specific डेटा    | `@name`, `@age`                  |
| Class Variable    | Shared डेटा             | `@@count`                        |
| Inheritance       | विरासत                  | Parent class की properties मिलना |
| Module            | Methods का bundle       | Reusable code                    |
| Mixin             | Class में module मिलाना | include / extend                 |

---

# `super` in Ruby — हिंदी में समझाया गया

Ruby में `super` का इस्तेमाल **parent class** के method को call करने के लिए किया जाता है। यह 3 तरह से काम करता है:

---

## ✅ 1. `super` (no arguments)

यह parent method को **same arguments के साथ** call करता है।

### उदाहरण:

```ruby
class Animal
  def speak(sound)
    puts "Animal says: #{sound}"
  end
end

class Dog < Animal
  def speak(sound)
    super           # passes same argument
    puts "Dog says: #{sound.upcase}"
  end
end

Dog.new.speak("bark")
```

### Output:

```
Animal says: bark
Dog says: BARK
```

---

## ✅ 2. `super()` — (empty parentheses)

यह parent method को **बिना arguments के** call करता है।

### उदाहरण:

```ruby
class Parent
  def greet(name)
    puts "Hello from Parent: #{name}"
  end
end

class Child < Parent
  def greet(name)
    super()   # no args passed
    puts "Hello from Child: #{name}"
  end
end

Child.new.greet("Ayush")
```

### Output:

```
Hello from Parent:
Hello from Child: Ayush
```

---

## ✅ 3. `super custom_args`

आप parent method को manually नए arguments भी दे सकते हैं।

### उदाहरण:

```ruby
class A
  def show(a, b)
    puts "A: #{a}, #{b}"
  end
end

class B < A
  def show(a, b)
    super(a * 2, b * 2)
    puts "B: #{a}, #{b}"
  end
end

B.new.show(2, 3)
```

### Output:

```
A: 4, 6
B: 2, 3
```

---

## ⭐ Bonus: `super` in `initialize`

Rails और Ruby applications में अक्सर constructors में `super` का प्रयोग होता है।

```ruby
class User
  def initialize(name)
    @name = name
  end
end

class Admin < User
  def initialize(name, role)
    super(name)         # pass only name
    @role = role
  end
end

admin = Admin.new("Ayush", "super_admin")
```

---

## ⭐ कब `super` नहीं उपयोग करना चाहिए?

* जब parent method में unwanted logic हो।
* जब arguments match न करते हों।
* जब पूरा नया behavior चाहिए।

---

## 🧠 Summary (सारांश)

| Version       | Meaning                           | कब उपयोग करें                  |
| ------------- | --------------------------------- | ------------------------------ |
| `super`       | same arguments parent को भेजता है | most common case               |
| `super()`     | कोई argument नहीं भेजता           | जब parent को कुछ नहीं भेजना हो |
| `super(args)` | custom arguments भेजता है         | जब arguments modify करने हों   |

---

## **1.5 Important Ruby Concepts**

### **Blocks**

```
3.times { puts "Hi" }
```

### **Procs & Lambdas**

* Code blocks stored as objects.
* Can be reused or passed to methods.

### **Enumerables**

* Common methods: `map`, `select`, `reject`, `reduce`
* Enable functional-style programming.

### **Exception Handling**

```
begin
  risky_operation
rescue => e
  puts e.message
end
```

### **File I/O**

* Read files with `File.read`
* Write files with `File.write`
* Open files using `File.open`

### **Gems & Bundler**

* Gems are Ruby libraries.
* Bundler manages dependencies via a `Gemfile`.

---

# 1.5 Important Ruby Concepts — Hinglish Version (MD File)

Yeh section Ruby ke sabse important concepts ko **easy Hinglish** me detail me explain karta hai. Saare examples beginner-friendly hai aur Rails me bhi kaam aayenge.

---

## ✅ 1. **Blocks**

Ruby me **block** ek chhota code ka piece hota hai jo method ko pass hota hai.

### Types of Blocks:

### ➤ `do..end`

```ruby
3.times do
  puts "Hello"
end
```

### ➤ `{ }` block

```ruby
3.times { puts "Hello" }
```

### Block with parameters:

```ruby
[1,2,3].each do |num|
  puts num * 10
end
```

### Real Use Case:

```ruby
File.open("data.txt") do |file|
  puts file.read
end
```

✔ File auto-close ho jata hai.

---

## ✅ 2. **Procs & Lambdas**

Blocks ko object ki tarah store karna ho toh **Proc** ya **Lambda** use hoti hai.

### ➤ Proc Example

```ruby
p = Proc.new { |x| puts x * 2 }
p.call(10)
```

### ➤ Lambda Example

```ruby
l = ->(x) { puts x * 2 }
l.call(10)
```

### Difference: Proc vs Lambda

| Feature         | Proc                       | Lambda                      |
| --------------- | -------------------------- | --------------------------- |
| Argument check  | Loose                      | Strict                      |
| Return behavior | Method se bahar nikal jata | Sirf lambda ke andar return |
| Syntax          | Proc.new                   | -> {}                       |

### Example:

```ruby
def test_proc
  p = Proc.new { return "From Proc" }
  p.call
  "After Proc"
end

puts test_proc  # From Proc


def test_lambda
  l = -> { return "From Lambda" }
  l.call
  "After Lambda"
end

puts test_lambda  # After Lambda
```

---

## ✅ 3. **Enumerables (map, select, reduce, etc.)**

Enumerable module Ruby collections ko powerful banata hai.

### ➤ map (transform)

```ruby
[1,2,3].map { |n| n * 10 }
# => [10, 20, 30]
```

### ➤ select (filter)

```ruby
[1,2,3,4].select { |n| n.even? }
# => [2, 4]
```

### ➤ reject (opposite of select)

```ruby
[1,2,3].reject { |n| n < 2 }
# => [2, 3]
```

### ➤ reduce/inject (accumulate)

```ruby
[1,2,3,4].reduce(0) { |sum, n| sum + n }
# => 10
```

---

## ✅ 4. **Exception Handling (begin–rescue–ensure)**

Ruby me errors handle karne ke liye exception handling use hoti hai.

### Basic Pattern:

```ruby
begin
  risky_operation
rescue => e
  puts "Error: #{e.message}"
ensure
  puts "Always runs"
end
```

### Specific Error Example:

```ruby
begin
  10 / 0
rescue ZeroDivisionError
  puts "Cannot divide by zero"
end
```

### Custom Error:

```ruby
class NotValidError < StandardError; end
raise NotValidError, "Invalid data!"
```

---

## ✅ 5. **File I/O (Reading & Writing Files)**

Ruby me files handle karna bohot simple hai.

### File Read:

```ruby
content = File.read("notes.txt")
puts content
```

### File Write:

```ruby
File.write("log.txt", "Hello World")
```

### File.open with block:

```ruby
File.open("data.txt", "r") do |file|
  puts file.readlines
end
```

### Append Mode:

```ruby
File.open("log.txt", "a") do |file|
  file.puts "New line added"
end
```

---

# Gems & Bundler — Hinglish Notes (MD File)

Yeh notes Gems aur Bundler ko **short, crisp, Hinglish** me explain karte hain. Interview aur revision dono ke liye perfect.

---

## 💎 Gems (Ruby Libraries)

Ruby me reusable code packages ko **Gems** bolte hain. Yeh community-made libraries hoti hain jisse aap apne project me easily features add kar sakte ho.

### Examples of Popular Gems:

* `rails` — Web framework
* `devise` — Authentication
* `pg` — PostgreSQL adapter
* `nokogiri` — XML/HTML parser
* `sidekiq` — Background jobs

### Basic Gem Commands:

```bash
gem install gem_name
gem uninstall gem_name
gem list
```

### Gem Use in Ruby Code:

```ruby
require 'nokogiri'
```

---

## 📦 Bundler (Project Dependency Manager)

Bundler ka kaam hai ensure karna ki:

* Project ke saare gems correct version me install ho.
* Team ke sab log same versions use karein.
* Production me version conflict na aaye.
* Dependencies safe and controlled rahein.

Rails me Bundler default included hota hai.

---

## 📁 Gemfile (Bundler ka main file)

Aap yaha define karte ho ki app ko konse gems chahiye.

### Example Gemfile:

```ruby
source "https://rubygems.org"

gem "rails", "~> 7.0"
gem "pg"
gem "devise"

group :development do
  gem "pry"
end

group :test do
  gem "rspec-rails"
end
```

---

## 🔧 Install Gems via Bundler

```bash
bundle install
```

Yeh command:

* Gems download karta hai
* Dependencies resolve karta hai
* `Gemfile.lock` generate karta hai

---

## 🔒 Gemfile.lock (Very Important)

`Gemfile.lock` me **exact gem versions** lock hoti hain.

Benefits:

* Dev & production me same versions
* No dependency conflict
* Stable CI/CD pipeline

---

## 🚀 Run Commands Using Bundler

```bash
bundle exec rails s
bundle exec rake db:migrate
bundle exec rspec
```

Yeh ensure karta hai ki project **Gemfile ke gems** hi use kare, system-wide gems nahi.

---

## 🆚 gem install vs bundle install

| Command           | Purpose                  |
| ----------------- | ------------------------ |
| `gem install xyz` | System-wide install      |
| `bundle install`  | Project-specific install |

Rails projects me hamesha use karo:

```
bundle install
bundle exec
```

---

## 🛠 Create Your Own Gem

Short example:

```bash
bundle gem my_gem
```

Bundler aapke liye complete gem structure create kar deta hai.

---

## 🎁 Summary

* **Gem** = Ruby library
* **Bundler** = Dependency manager
* **Gemfile** = Gems ki list
* **Gemfile.lock** = Exact versions locked
* **bundle install** = Gems install
* **bundle exec** = Commands ko correct gem version ke sath run karna

---

---

## 🎉 Summary

* Blocks → Temporary code
* Procs/Lambdas → Blocks as objects
* Enumerables → map/select/reduce
* Exception Handling → begin/rescue
* File I/O → read/write files
* Gems → external libraries
* Bundler → dependency manager

---



