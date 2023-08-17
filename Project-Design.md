## Design of the project
Data points
* ### 50 Products
* ### 50 Countries
* ### 15 Ecom sites per country
* ### 100 Shops per Ecom site per hour
---------------------------------------
## Strategies
---------
<div data-pm-slice="1 1 []" data-en-clipboard="true"><b>Customer journey</b></div><div><br></div><div><a href="https://www.mbaskool.com/business-concepts/marketing-and-strategy-terms/12173-hierarchy-of-effects-theory.html" rev="en_rl_none">Lavidge and Steiner model</a></div><div><br></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">1) AWARENESS:</span></b><span style="font-size: 15px;"> In this step,the customer becomes </span><b><span style="font-size: 15px;">aware of the existence</span></b><span style="font-size: 15px;"> of the product.</span></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">2) KNOWLEDGE:</span></b><span style="font-size: 15px;"> The customer comes to know about the </span><b><span style="font-size: 15px;">features and uses</span></b><span style="font-size: 15px;"> of the product.</span></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">3) LIKING:</span></b><span style="font-size: 15px;"> The customer develops a </span><b><span style="font-size: 15px;">favourable attitude</span></b><span style="font-size: 15px;"> towards the product.</span></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">4) PREFERENCE:</span></b><span style="font-size: 15px;"> Here,the customer </span><b><span style="font-size: 15px;">develops preference</span></b><span style="font-size: 15px;"> for the said brand over other competitive products or substitutes.</span></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">5) CONVICTION:</span></b><span style="font-size: 15px;"> This step involves a </span><b><span style="font-size: 15px;">desire to buy</span></b><span style="font-size: 15px;"> the product.The customer is convinced of a good purchase.</span></div><div><span style="font-size: 15px;"> </span><b><span style="font-size: 15px;">6) PURCHASE:</span></b><span style="font-size: 15px;"> The customer makes the </span><b><span style="font-size: 15px;">actual purchase</span></b><span style="font-size: 15px;">.</span></div><div><span style="font-size: 15px;"><span data-markholder="true"></span></span></div><div><span style="font-size: 15px;">

Inputs - </span></div><ol><li><div><span style="font-size: 15px;">Search engine rank (based on search, keyword......)</span></div></li><li><div><span style="font-size: 15px;">DoWell rank (based on consumer perspective)</span></div></li></ol><div><span style="font-size: 15px;">Relevance of the &lt;image/video/news/links/map/shopping&gt; to create &lt;Awareness/Knowledge/Liking/Preference/Conviction/Purchase&gt; among consumers of &lt;product&gt;</span></div><div><span style="font-size: 15px;"><span data-markholder="true"></span></span></div><div><b><span style="font-size: 15px;"> 

## Data collection method</span></b></div><div><span style="font-size: 15px;"><span data-markholder="true"></span></span></div><div><span style="font-size: 15px;">Data collection instance</span></div>

  | 1. Links (L) | 2. Images (I) | 3. Videos (V) | 4. Maps (M) | 5. Shopping (S) | 6. News (N)
-- | -- | -- | -- | -- | -- | --
Product 1 | P1.L | P1.I | P1.V | P1.M | P1.S | P1.N
Product 2 | P2.L | P2.I | P2.V | P2.M | P2.S | P2.N
Product 3 | P3.L | P3.I | P3.V | P3.M | P3.S | P3.N
Product 4....50 |   |   |   |   |   |  

<div data-pm-slice="1 1 []" data-en-clipboard="true">Instance cycle - P1....50.L/I/V/M/S/N</div><div><br></div>

  | Day1 | Day 2 | Day3 | Day 4....365
-- | -- | -- | -- | --
Country 1 | C1.D1.P1.L | C1.D2.P1.L | C1.D3.P1.L | C1.D4.P1.L
Country 2 | C2.D1.P1.L | C2.D2.P1.L | C2.D3.P1.L | C2.D4.P1.L
Country 3 | C3.D1.P1.L | C3.D2.P1.L | C3.D3.P1.L | C3.D4.P1.L
Country 4...50 | C4..50.D1.P1.L | C4..50.D2.P1.L | C4..50.D3.P1.L | C4..50.D4.P1.L

<div data-pm-slice="1 1 []" data-en-clipboard="true">Repeat for P2......50 for L,I,V,M,S,N</div><div><br></div><div>Data points - Cx.Dx.Px.L/I/V/M/S/N</div><div><br></div>

Search engine Ranks | 1. Links (L) | 2. Images (I) | 3. Videos (V) | 4. Maps (M) | 5. Shopping (S) | 6. News (N)
-- | -- | -- | -- | -- | -- | --
1 | C1.D1.P1.L1 | C1.D1.P1.I1 | C1.D1.P1.V1 | C1.D1.P1.M1 | C1.D1.P1.S1 | C1.D1.P1.N1
2 | C1.D1.P1.L2 | C1.D1.P1.I2 | C1.D1.P1.V2 | C1.D1.P1.M2 | C1.D1.P1.S2 | C1.D1.P1.N2
3 | C1.D1.P1.L3 | C1.D1.P1.I3 | C1.D1.P1.V3 | C1.D1.P1.M3 | C1.D1.P1.S3 | C1.D1.P1.N3
4 | C1.D1.P1.L4 | C1.D1.P1.I4 | C1.D1.P1.V4 | C1.D1.P1.M4 | C1.D1.P1.S4 | C1.D1.P1.N4
5....10000 | C1.D1.P1.L 5....10000 | C1.D1.P1.I 5....10000 | C1.D1.P1.V 5....10000 | C1.D1.P1.M 5....10000 | C1.D1.P1.S 5....10000 | C1.D1.P1.N 5....10000

## Data Processing


<div data-pm-slice="1 0 []" data-en-clipboard="true">DoWell Ranking</div><div><br></div>

  | Method 1- Independent ranking | Method 2- Dependent ranking
-- | -- | --
Process | Independent ranking based on distance.  Measuring distance of (L/I/V/M/S/N) from (consumer's ideal product's L/I/V/M/S/N) in (country) based  (instance) | Dependent ranking based on distance from 1st result shown by search engine.  Measuring distance of (L/I/V/M/S/N) from (1st result of L/I/V/M/S/N) in (country) based  (instance)
Axiom | Consumer's ideal product's L/I/V/M/S/N  for (product) in (country) | Search engine's 1st result for L/I/V/M/S/N  for (product) in (country)
Pros | Easy for correlation with search engine ranking | Ideal product is defined.  Variables are dynamic, need not fix before processing
Cons | Defining ideal product is tough and will have error | Correlation is not possible with search engine ranking, because contextual dependency is established during ranking process. This is just an additional layer of analysis on search engine results.
Measuring method for distance | Step 1 - Define all variables (V0 /1,2,3..of (L/I/V/M/S/N) ) of ideal product, set it as 100%, set as axiom > Step 2 - Identify values of same variable for the data point in (Vx /1,2,3.. of (L/I/V/M/S/N) ) > Step 3 - Measure relative distance between V0 and Vx mark in ratio scale | Step 1 - Define all variables (V0 /1,2,3..of (L/I/V/M/S/N) ) of search engine's first result, set it as 100%, set as axiom > Step 2 - Identify values of same variable for the data point in (Vx /1,2,3.. of (L/I/V/M/S/N) ) > Step 3 - Measure relative distance between V0 and Vx mark in ratio scale
Mathematical Model | V0.1*w1+V0.2*w2+V0.3*w3.....+e = Y. Set V0.1/2/3... as 10 for all variables. Set w1,2,3,... to 10 for all variables of ideal product (Y). Model for data points > Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Awareness). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Knowledge). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Liking). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Preference). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Conviction). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Purchase). Assume then optimise w1,2,3,...  for all variables of data point (y') | V0.1*w1+V0.2*w2+V0.3*w3.....+e = Y. Set V0.1/2/3... as 10 for all variables. Set w1,2,3,... to 10 for all variables of search engine's first product (Y). Model for data points > Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Awareness). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Knowledge). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Liking). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Preference). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Conviction). Vx.1*w1+Vx.2*w2+Vx.3*w3.....+e = y'(Purchase). Assume then optimise w1,2,3,...  for all variables of data point (y')
Measurement process for each product (without clicking results from search engines) | Identify OBJECT (O1,2,3..) in data point > Identify BRAND (B1,2,3,..) in data points > Identify LOGO (L1,2,3,..) in data points > Identify TEXT (L1,2,3,..) in data points > Measure Vx.1/2/3...... > Apply mathematical model for y' (Awareness/Knowledge/Liking/Preference/Conviction/Purchase) > Measure the distance of y' from axiom Y > Calculate relative distance between data points (Y -y'.1), (y'.1 - y'.2), (y'.2 - y'.3)...... | Identify OBJECT (O1,2,3..) in first result of  (L/I/V/M/S/N) in search engine > Identify BRAND (B1,2,3,..) in first result of  (L/I/V/M/S/N) in search engine > Identify LOGO (L1,2,3,..) in first result of  (L/I/V/M/S/N) in search engine > Identify TEXT (L1,2,3,..) in first result of  (L/I/V/M/S/N) in search engine > Measure V0.1/2/3...... > Apply mathematical model for Y .....Identify OBJECT (O1,2,3..) in data point > Identify BRAND (B1,2,3,..) in data point > Identify LOGO (L1,2,3,..) in data point > Identify TEXT (L1,2,3,..) in data point > Measure Vx.1/2/3...... > Apply mathematical model for y' (Awareness/Knowledge/Liking/Preference/Conviction/Purchase) > Measure the distance of y' from axiom Y > Calculate relative distance between data points (Y -y'.1), (y'.1 - y'.2), (y'.2 - y'.3)......


## Analysis
Prepare frequency tables
