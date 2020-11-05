HW operation mode: **complex**

With a complex HW connection, all requests sent to the system are saved and form a cast of network activity. 
To view the cast, you need to enter the following command into the terminal

```console
 php "Hammer&Wrench.php" --monitor.network --monitor.body  
```

#### Arguments
###### `--monitor.network`
Shows network request monitor

###### `--monitor.body`
Adds query bodies to the query map output result