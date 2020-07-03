**Issue:** Variable initialized(x1,y2,x2,y2) not displaying value when running the program in Graph class. <br>
**Solution:** Creating another constructor with different parameters to pass the value because the Graph class is called again in frame.add(newGraph()). <br>

**Issue:** Cannot generate a suitable graph that doesn't connect to each other <br>
**Solution:** Did some research and try and error a few JFreechart and finally able to choose the XY line graph and manipulate it to fit our requirements<br>

**Issue:** Problem in stopping the thread from running using Runnable<br>
**Solution:** implement executorService to stop the thread using shutdown() method<br>

**Issue:** Timer doesn't run concurrently with the thread <br>
**Solution:** Use the same threadpool for thread and timer<br>





