The Thor is very cool!

The following is an example:

```ruby
class Example < Thor
  include Thor::Actions
  desc "init_example", " you can write some description"
  method_options :force => :boolean, :aliases => "-f"
  def init_example
    require './config/environment' # require rails environments
    
    if options[:force]
      if yes?("WARN: Are u sure ?",:yellow)
        delete_sql = "truncate examples"
        say "delete all datas from examples ... ", :red 
        ActiveRecord::Base.connection.execute(delete_sql)
      else
        say "Cancel!", :red 
        return
      end
    end

    #TODO
  end
end

```