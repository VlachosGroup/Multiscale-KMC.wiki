**ODE**  
Run models from a single m file. Analysis is automatic.

**Single time-scale**  
- Create many folders with different random seeds. Run the many jobs, preferably on the server. Use the analysis scripts to gather the data and process.  
- To run many replicates, make sure each job has access to the m files in the STSKMC and Network folders.  
- Point the analysis script to the folder with the jobs and run. Graphs, etc. will appear.  
- Sample data is available at [link].

**Two time-scale**  
- Point the analysis script to the folder with the jobs and run. This creates more binary files with the analysis complete. Then run the plotting script and graphs, etc. will appear.  
- To run many replicates, make sure each job has access to the m files in the TTSKMC and Network folders.
- Sample data is available at [link].