There are two output files.

### species_avg.out

Contains a table with the population profiles for each species.

```
Time    A       B       C
0	100	0	0	
0.1	55.14	37.102	7.758
...
9.9	0.015	0.018	99.967	
10	0.009	0.023	99.968	
```

### sensitivities.out

Contains a table for each species, with the sensitivity profiles for each parameter.

```
A

Time 	k1	      k2	  k3	
0	0	      0	          0	
0.1	-34.3618      -12.3738	  -3.43272
...
9.9	0.60226	      0.115044	  -0.13159	
10	-0.706654     -0.892604	  -0.05226

B

Time 	k1	      k2	  k3	
0	0	      0	          0	
0.1	28.0757	      2.15473	  -3.78631
...
9.9	-0.995014     -0.867165	  -0.156703	
10	-0.0193514    -0.0513063  -0.2276	

...	
```