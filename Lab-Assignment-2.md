<h1>Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.</h1><br>
<h3> Transformations: </h3><br>

<p>The transformations written for this assignment will group together all those words that start with the same letter</p><br>
<p>val wordRDD = input.flatMap(_.split(" "))<br>
    //Transformation 1<br>
each input item can be mapped to 0 or more output items</p><br>

    <p>val y = wordRDD.groupBy(_.charAt(0))<br>
    //Transformation 2<br>
When called on a dataset of (K, V) pairs, returns a dataset of (K, Iterable<V>) pairs.</p><br>

<h3> Actions: </h3><br>
<p>The actions of the program will save the output in a text file and will also collect the output</p><br>
    <p>y.saveAsTextFile("outputFile1")<br>
    //Action 1<br>
Write out the elements of the data set as a text file in a filepath directory</p><br>

    <p>val o=y.collect()<br>
    //Action 2<br>
collect returns the elements of the dataset as an array back to the driver program.</p><br>

<h3>Screen Shots of the output File </h3><br>

<img src="https://github.com/meghanagabhushan/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LabAssignment-2/Document/output2.PNG"><br>
<img src="https://github.com/meghanagabhushan/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LabAssignment-2/Document/Output1.PNG"><br>

<h3>Present your use case in map reduce paradigm</h3><br>

<img src="https://github.com/meghanagabhushan/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LabAssignment-2/Document/lab2-diagram.png"><br>



