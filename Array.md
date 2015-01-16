[Home](https://github.com/DouglasAllen/book_of_ruby_code/wiki/_Home)
```ruby
# http://www.ruby-doc.org/core-2.2.0/Array.html
# http://www.rubyist.net/~slagell/ruby/arrays.html
# http://www.techotopia.com/index.php/Understanding_Ruby_Arrays
# http://www.techotopia.com/index.php/Advanced_Ruby_Arrays

procs = []
#=> []
procs[1] = "Procs"
#=> "Procs"
procs[2] = "Blocks"
#=> "Blocks"
procs[3] = "Lambdas"
#=> "Lambdas"
procs.each {|ae| puts ae }
#=> Procs
#=> Blocks
#=> Lambdas
#=> [nil, "Procs", "Blocks", "Lambdas"]
procs[4] = nil
#=> nil
procs
#=> [nil, "Procs", "Blocks", "Lambdas", nil]

```