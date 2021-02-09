if you have trouble with time zone even after configure the time zone on raspberry/PC

Please SSH into your octopi.local.
Type "date" - you will probably get returned the wrong time (unset = set to London time).
Type "sudo dpkg-reconfigure tzdata" and select your time zone.