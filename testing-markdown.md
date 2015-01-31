<dl>
  <dt><strong>Lower cost</strong></dt>
  <dd>The new version of this product costs significantly less than the
      previous one!</dd>
  <dt><strong>Easier to use</strong></dt>
  <dd>We've changed the product so that it's much easier to use!</dd>
  <dt><strong>Safe for kids</strong></dt>
  <dd>You can leave your kids alone in a room with this product and they
      won't get hurt (not a guarantee).</dd>
</dl>
[cat]   small domestic animal

Rubylearning Day 02:: Beginning Sinatra

[Home](https://github.com/DouglasAllen/book_of_ruby_code/wiki/_Home)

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