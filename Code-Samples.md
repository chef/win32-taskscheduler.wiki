### Create a new TaskScheduler object
<pre>ts = Win32::TaskScheduler.new</pre>

### List all tasks
<pre>ts.tasks.each{ |name| puts name }</pre>

### Activate a specific task
<pre>ts.activate('my_task')</pre>

### Delete a specific task
<pre>ts.delete('my_task')</pre>

### Explicitly run a specific task
<pre>ts.run('my_task')</pre>

### Associate the TaskScheduler handle with a specific task without running it
<pre>ts.activate('my_task')</pre>

### Save the current task. Only sensical if a trigger has been set. [DEPRECATED]
<pre>
ts.save # Default location
ts.save("C:\\My Folder\\my_task.job") # Explicit location
</pre>