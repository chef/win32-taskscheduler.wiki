## Description

The win32-taskscheduler library is a Ruby interface to the MS Windows Task Scheduler. The task scheduler is roughly analogous to the Unix cron daemon.

## Synopsis
<pre>
require 'win32/taskscheduler'
include Win32

ts = TaskScheduler.new

# This trigger will create a task that runs the first and last week of April and May
# on Monday and Friday. It will start running on April 25th, 2014 at 11:05pm.

trigger = {
  :start_year   => 2014,
  :start_month  => 4,
  :start_day    => 25,
  :start_hour   => 23,
  :start_minute => 5,
  :trigger_type => TaskScheduler::MONTHLYDOW,
  :type => {
    :weeks        => TaskScheduler::FIRST_WEEK | TaskScheduler::LAST_WEEK,
    :days_of_week => TaskScheduler::MONDAY | TaskScheduler::FRIDAY,
    :months       => TaskScheduler::APRIL | TaskScheduler::MAY
  }
}

ts.new_work_item('my_task', trigger)
ts.application_name = 'notepad.exe'
ts.save # 0.2.x only
</pre>

## See Also

[Code Samples](https://github.com/djberg96/win32-taskscheduler/wiki/Code-Samples)