Thor comes with several actions which helps with script and generator tasks.  You
might be familiar with them since some came from Rails Templates.  They are:
<tt>say</tt>, <tt>ask</tt>, <tt>yes?</tt>, <tt>no?</tt>, <tt>add_file</tt>,
<tt>remove_file</tt>, <tt>copy_file</tt>, <tt>template</tt>, <tt>directory</tt>,
<tt>inside</tt>, <tt>run</tt>, <tt>inject_into_file</tt> and a couple more. 

To use them, you just need to include Thor::Actions in your Thor classes:

    class App < Thor
      include Thor::Actions
      # tasks
    end

Some actions like copy file requires that a class method called source_root is
defined in your class.  This is the directory where your templates should be
placed.  Be sure to check the documentation on [Thor::Actions](http://rdoc.info/github/wycats/thor/master/Thor/Actions).
