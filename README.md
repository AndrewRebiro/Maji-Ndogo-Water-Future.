# Maji-Ndogo-Water-Future. SCM223-1310/2025
git init
git add Maji_Ndogo_Project_Progress.sql
/*
  Maji Ndogo Water Project: From Analysis to Action
  Description: This script creates a Project_progress table and populates it with 
  actionable tasks for engineering teams based on water source data.
*/

-- 1. Create the Project_progress table
CREATE TABLE IF NOT EXISTS Project_progress (
    Project_id SERIAL PRIMARY KEY,
    source_id VARCHAR(20) NOT NULL,
    Address VARCHAR(50),
    Town VARCHAR(30),
    Province VARCHAR(30),
    Source_type VARCHAR(50),
    Improvement VARCHAR(50),
    Source_status VARCHAR(50) DEFAULT 'Backlog' CHECK (Source_status IN ('Backlog', 'In progress', 'Complete')),
    Date_of_completion DATE,
    Comments TEXT
);

-- 2. Populate the table with filtered data and improvement logic
INSERT INTO Project_progress (source_id, Address, Town, Province, Source_type, Improvement)
SELECT 
    ws.source_id, 
    l.address, 
    l.town_name, 
    l.province_name, 
    ws.type_of_water_source,
    CASE 
        -- Logic for River sources
        WHEN ws.type_of_water_source = 'river' 
            THEN 'Drill wells'
        
        -- Logic for Wells based on pollution results
        WHEN wp.results = 'Chemical' 
            THEN 'Install RO filter'
        WHEN wp.results = 'Biological' 
            THEN 'Install UV and RO filter'
        
        -- Logic for Shared Taps with queue times >= 30 mins
        WHEN ws.type_of_water_source = 'shared_tap' AND v.time_in_queue >= 30 
            THEN CONCAT('Install ', FLOOR(v.time_in_queue / 30), ' taps nearby')
        
        -- Logic for Broken Home Taps
        WHEN ws.type_of_water_source = 'tap_in_home_broken' 
            THEN 'Diagnose local infrastructure'
            
        ELSE 'General Maintenance' 
FROM water_source AS ws
LEFT JOIN well_pollution AS wp ON ws.source_id = wp.source_id
INNER JOIN visits AS v ON ws.source_id = v.source_id
INNER JOIN location AS l ON l.location_id = v.location_id
WHERE v.visit_count = 1 
  AND (
      (ws.type_of_water_source = 'shared_tap' AND v.time_in_queue >= 30) OR
      (wp.results != 'Clean' AND wp.results IS NOT NULL) OR
      (ws.type_of_water_source IN ('river', 'tap_in_home_broken'))
  );

-- 3. Verification query (Optional for script documentation)
-- SELECT * FROM Project_progress;

git commit -m "Add final project progress table and improvement logic"
git push -u origin main
