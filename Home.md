### Welcome to the book_of_ruby_code wiki!

[Array](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Array)

[Class](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Class)

[Comparable](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Comparable)

[Enumerable](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Enumerable)

[Exception](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Exception)

[Hash](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Hash)

[Kernel](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Kernel)

[Module](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Module)

[Object](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Object)

[Proc](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Proc)

[Regexp](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Regexp)

[String](https://github.com/DouglasAllen/book_of_ruby_code/wiki/String)

[Variables](https://github.com/DouglasAllen/book_of_ruby_code/wiki/Variables)

```ruby
# eval.rb
line = ''
indent = 0
$stdout.sync = true
print "ruby > "
loop do
  l = gets
  if l.nil?
    break if line.empty?
  else
    line += l
    if l =~ /,\s*$/
      print "ruby| "
      next
    end
    if l =~ /^\s*(class|module|def|if|unless|case|while|until|for|begin)\b[^_]/
      indent += 1
    end
    if l =~ /^\s*end\b[^_]/
      indent -= 1
    end
    if l =~ /\{\s*(\|.*\|)?\s*$/
      indent += 1
    end
    if l =~ /^\s*\}/
      indent -= 1
    end
    if indent > 0
      print "ruby| "
      next
    end
  end
  begin
    print eval(line).inspect, "\n"
  rescue ScriptError, StandardError
    printf "ERR: %s\n", $! || 'exception raised'
  end
  break if l.nil?
  line = ''
  print "ruby> "
end
print "\n"

```
ruby> puts "Hello Ruby!

ruby> "Hello Ruby!\n".send :display

ruby> STDOUT.methods
