[des]

1.
 
99.

`puts "h"`

[Home](https://github.com/DouglasAllen/book_of_ruby_code/wiki/_Home)

###   Rubylearning Day 02   
--------------------------------------------------------------------------------------------------------------
```Ruby
    require 'sinatra'
 
    get '/' do
 
      'Hello Rubyists'
   
    end
```
--------------------------------------------------------------------------------------------------------------
```Ruby
     require 'sinatra'
 
     before do
 
       set :display_string, 'Welcome from RubyLearning again!'
 
     end
 
     get '/' do
 
       settings.display_string
   
     end
```