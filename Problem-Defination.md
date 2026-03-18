
body{
font-family: Arial, sans-serif;
background:#f5f5f5;
}

table{
border-collapse: collapse;
width: 100%;
background: white;
}

th, td{
border:1px solid #999;
padding:8px;
text-align:left;
}

th{
background:#6c8ebf;
color:white;
}


</head>

<body>

<h2>Garland Making Machine – Requirement Analysis</h2>

<table>

<tr>
<th>sl no</th>
<th>question</th>
<th>answer</th>
<th>objective</th>
<th>function</th>
<th>constraint</th>
</tr>

<tr>
<td>1</td>
<td>should the garland machine operate automatically</td>
<td>semi automatic operation prefered</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>2</td>
<td>what is the maximum budget for building the prototype</td>
<td>around 4000</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>3</td>
<td>should the machine indicate when it is running</td>
<td>a beap sound can be used</td>
<td></td>
<td class="func">yes</td>
<td></td>
</tr>

<tr>
<td>4</td>
<td>what type of power source should be used</td>
<td>electric dc motor supply</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>5</td>
<td>how many flowers should be placed during each operation</td>
<td>one flower at a time</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>6</td>
<td>what should be the size of the machine</td>
<td>nearly 1.5 * 1.5 * 1.5 ft</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>7</td>
<td>how heavy should the machine be</td>
<td>lightweight</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>8</td>
<td>what should be the appearance of the machine</td>
<td>simple and neat</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>9</td>
<td>what is the deadline for completing the design</td>
<td>about 3 months</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>10</td>
<td>how should the flowers be supplied to the machine</td>
<td>manually by operator</td>
<td></td>
<td class="func">yes</td>
<td></td>
</tr>

<tr>
<td>11</td>
<td>what varieties of flowers should the machine support</td>
<td>artificial flowers</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>12</td>
<td>should the machine be easily portable</td>
<td>yes</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>13</td>
<td>should the machine arrange flowers in proper sequence</td>
<td>flowers must be aligned correctly</td>
<td></td>
<td class="func">yes</td>
<td></td>
</tr>

<tr>
<td>14</td>
<td>should the machine bind flowers using thread automatically</td>
<td>yes, thread tying mechanism</td>
<td></td>
<td class="func">yes</td>
<td></td>
</tr>

<tr>
<td>15</td>
<td>should the machine keep equal spacing between the flowers</td>
<td>yes, spacing should be uniform</td>
<td></td>
<td class="func">yes</td>
<td></td>
</tr>

<tr>
<td>16</td>
<td>should the machine reduce physical efforts of workers</td>
<td>manual work should be minimised</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>17</td>
<td>should the machine increase the speed of garland production</td>
<td>faster than manual</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>18</td>
<td>should the machine handle flowers gently to avoid damage</td>
<td>delicate handling</td>
<td class="obj">yes</td>
<td></td>
<td></td>
</tr>

<tr>
<td>19</td>
<td>should the machine require minimal servicing</td>
<td>maintenance should be least</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

<tr>
<td>20</td>
<td>should the machine include safety features for the operators</td>
<td>yes, safety is priority</td>
<td></td>
<td></td>
<td class="cons">yes</td>
</tr>

</table>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Identifying the Client's Objective</title>

<style>
body{
font-family: Arial, sans-serif;
}

table{
border-collapse: collapse;
width: 60%;
}

td, th{
border:1px solid #999;
padding:8px;
}

th{
font-size:24px;
text-align:right;
}

</style>

</head>

<body>

<table>

<tr>
<th colspan="2">identifying the clients objective</th>
</tr>

<tr>
<td>1</td>
<td>semi-automatic</td>
</tr>

<tr>
<td>2</td>
<td>lightweight</td>
</tr>

<tr>
<td>3</td>
<td>simple and usually neat</td>
</tr>

<tr>
<td>4</td>
<td>portable</td>
</tr>

<tr>
<td>5</td>
<td>minimised manual work</td>
</tr>

<tr>
<td>6</td>
<td>delicate handling</td>
</tr>

</table>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Problem Definition</title>

<style>
body{
font-family: Arial, sans-serif;
margin:40px;
}

.container{
width:70%;
border:1px solid #999;
padding:20px;
background:#f9f9f9;
}

h2{
color:#2c3e50;
}

p{
font-size:16px;
line-height:1.6;
text-align:justify;
}
</style>

</head>

<body>

<div class="container">

<h2>Problem Definition 1.1</h2>

<p>
Design a semi-automatic, lightweight, portable, and easy-to-use garland making machine 
that can arrange and tie flowers efficiently while maintaining a simple and neat design. 
The machine should minimize manual effort and handle flowers delicately to avoid damage, 
while producing uniform garlands in an efficient and economical manner.
</p>

</div>

</body>

</html>

<!DOCTYPE html>
<html>
<head>
<title>Identifying the Constraints</title>

<style>
body{
font-family: Arial, sans-serif;
margin:40px;
}

table{
border-collapse: collapse;
width:60%;
}

td, th{
border:1px solid #999;
padding:8px;
}

th{
font-size:22px;
text-align:center;
background:#f2f2f2;
}

</style>

</head>

<body>

<table>

<tr>
<th colspan="2">Identifying the Constraints</th>
</tr>

<tr>
<td>1</td>
<td>budget of around 4000</td>
</tr>

<tr>
<td>2</td>
<td>one flower at a time to be stitched</td>
</tr>

<tr>
<td>3</td>
<td>dimension of 1.5 × 1.5 × 1.5 ft</td>
</tr>

<tr>
<td>4</td>
<td>time limit of 3 months</td>
</tr>

<tr>
<td>5</td>
<td>the machine should support artificial flowers</td>
</tr>

</table>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Problem Definition 1.2</title>

<style>
body{
font-family: Arial, sans-serif;
margin:40px;
}

.container{
width:70%;
border:1px solid #999;
padding:20px;
background:#f9f9f9;
}

h2{
color:#2c3e50;
}

p{
font-size:16px;
line-height:1.6;
text-align:justify;
}
</style>

</head>

<body>

<div class="container">

<h2>Problem Definition 1.2</h2>

<p>
Design and develop a garland making machine within a budget of around ₹4000 that is capable 
of stitching one flower at a time to form a continuous garland. The machine should be compact 
with approximate dimensions of 1.5 ft × 1.5 ft × 1.5 ft and must be completed within a time 
limit of 3 months. Additionally, the machine should be capable of handling artificial flowers 
effectively while producing a neat and consistent garland.
</p>

</div>

</body>

</html>

<!DOCTYPE html>
<html>
<head>
<title>Identifying Functions</title>

<style>
body{
font-family: Arial, sans-serif;
margin:40px;
}

table{
border-collapse: collapse;
width:65%;
}

td, th{
border:1px solid #999;
padding:8px;
}

th{
font-size:22px;
text-align:center;
background:#f2f2f2;
}

</style>

</head>

<body>

<table>

<tr>
<th colspan="2">Identifying Functions</th>
</tr>

<tr>
<td>1</td>
<td>the flowers should be supplied manually to the machine</td>
</tr>

<tr>
<td>2</td>
<td>the vibrating machine pushes the flower forward towards motor</td>
</tr>

<tr>
<td>3</td>
<td>flowers are aligned properly with inclined tube</td>
</tr>

<tr>
<td>4</td>
<td>consume power as electric dc motor supply</td>
</tr>

</table>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Problem Definition 1.3</title>

<style>
body{
font-family: Arial, sans-serif;
margin:40px;
}

.container{
width:70%;
border:1px solid #999;
padding:20px;
background:#f9f9f9;
}

h2{
color:#2c3e50;
}

p{
font-size:16px;
line-height:1.6;
text-align:justify;
}

</style>

</head>

<body>

<div class="container">

<h2>Problem Definition 1.3</h2>

<p>
Design a garland making machine in which flowers are supplied manually by the operator and are properly aligned through an inclined tube before stitching. The machine should use a vibrating mechanism to push the flowers forward towards the motor-driven stitching mechanism. The system should be powered by an electric DC motor supply to ensure smooth and efficient operation while forming a continuous garland.
</p>

</div>

</body>
</html>