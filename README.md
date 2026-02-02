# **Phillies Research and Information**
  
## **Description (Motivation? The why? Solved Problems?)**
      Goal: Design and implement an efficient Python pipeline that cleans, validates, and enriches the
            raw data from the batch_raw.json file into a clean and flat dataset.
      Goal: Create a meaningful aggregation from the dataset you created above to evaluate hitter
            performance.
    
## **Table of Contents** 
      
  - [Data Dictionary](#data)
  - [Notes](#notes)
  - [Installation Instructions](#libraries)
  - [Short Answer Questions](#questions)
  -[Links](#links)
      
## **Data Dictionary <a id="data"></a>**
| Column                  | Type          | Units  | Description                                                    |
| ----------------------- | ------------- | ------ | -------------------------------------------------------------- |
| game_id                 | string        | —      | Unique game identifier                                         |
| pitch_event_id          | string        | —      | Unique pitch event ID                                          |
| batter_id               | string        | —      | Batter MLB ID (only present on contact events)                 |
| events_n                | integer       | —      | Number of events associated with pitch                         |
| pitch_type              | string        | —      | Type of pitch (Sinker, Slider, etc.)                           |
| pitch_result            | string        | —      | Outcome (Strike, Ball, etc.)                                   |
| pitch_action            | string / dict | —      | Subtype of result (Called, `{}` = swinging strike)             |
| pitch_speed_mph         | float         | mph    | Pitch velocity at release                                      |
| pitch_spin_rpm          | float         | rpm    | Pitch spin rate                                                |
| exit_velocity_mph       | float         | mph    | Speed of ball off bat (contact only)                           |
| is_swing                | boolean       | —      | Whether batter swung (derived from bat tracking presence)      |
| ball_samples_n          | integer       | frames | Number of ball tracking samples                                |
| ball_t_start            | float         | sec    | Time of first ball sample                                      |
| ball_t_end              | float         | sec    | Time of last ball sample                                       |
| ball_dt                 | float         | sec    | Ball tracking duration                                         |
| ball_pos0_x             | float         | ft     | Ball X at release                                              |
| ball_pos0_y             | float         | ft     | Ball Y at release                                              |
| ball_pos0_z             | float         | ft     | Ball Z at release                                              |
| ball_posN_x             | float         | ft     | Ball X at final frame                                          |
| ball_posN_y             | float         | ft     | Ball Y at final frame                                          |
| ball_posN_z             | float         | ft     | Ball Z at final frame                                          |
| ball_release_speed      | float         | mph    | Ball speed at first frame                                      |
| ball_avg_speed          | float         | mph    | Average ball speed                                             |
| ball_max_speed          | float         | mph    | Max ball speed                                                 |
| ball_avg_acc_mag        | float         | mph/s  | Average acceleration magnitude                                 |
| ball_max_acc_mag        | float         | mph/s  | Max acceleration magnitude                                     |
| bat_samples_n           | integer       | frames | Number of bat tracking samples                                 |
| bat_t_start             | float         | sec    | Time of first bat sample                                       |
| bat_t_end               | float         | sec    | Time of last bat sample                                        |
| bat_dt                  | float         | sec    | Bat tracking duration                                          |
| flight_time_s           | float         | sec    | Ball flight duration (`ball_dt`)                               |
| plate_delta_z_ft        | float         | ft     | Change in ball vertical position (`ball_posN_z - ball_pos0_z`) |
| valid_pitch_speed_mph   | boolean       | —      | Pitch speed within 30–110 mph                                  |
| valid_exit_velocity_mph | boolean       | —      | Exit velocity within 0–130 mph                                 |
| valid_spin_rpm          | boolean       | —      | Spin rate within 0–6000 rpm                                    |
| valid_flight_time_s     | boolean       | —      | Ball flight within 0–2 sec                                     |
| valid_event_type        | boolean       | —      | Event type is valid                                            |
| has_ball_tracking       | boolean       | —      | Ball tracking present                                          |
| has_bat_tracking        | boolean       | —      | Bat tracking present                                           |

## Notes

- batter_id is only present on contact events (Hit) making Whiff Rates uncalculable.

- Swing and whiff analysis would require enrichment with plate appearance or lineup context.

- {} in pitch_action combined with pitch_result = 'Strike' indicates a swinging strike (whiff)? Still no associated BatterID

pos = [x, y, z]
Is that:
x = horizontal toward/away 1B
y = toward home plate
z = vertical

      
## **Installation Instructions <a id="libraries"></a>** 
  Python Libraries
  - Pandas
  - duckdb
  - pathlib
  - math
  - json
  - typing
  (See source code for installations)

  Will need to update file paths to local machine desired path and json data location
## **Short Answer Questions <a id="questions"></a>**
# Feature Justification 
Briefly explain the custom feature you added to the dataset during the enrichment phase. Why did you choose this specific metric, and how does it add value for evaluating a hitter's mechanics or approach?

I added flight_time_s (ball tracking duration) and plate_delta_z_ft (change in ball Z from first to last tracked point). I chose these because they summarize pitch “shape” and time window in a simple, model-ready way without requiring full physics modeling. flight_time_s approximates how long the hitter had to perceive the pitch and decide to swing, which helps contextualize swing/whiff behavior across different pitch types/velocities. plate_delta_z_ft represents vertical movement over the tracked path, which influences swing plane matching and contact quality. Together they add value by linking hitter outcomes to the physical characteristics that drive decision-making and mechanics (timing + vertical movement).
# Data Quality & Observability 
In the pipeline, you implemented logic to handle cases where tracking data (samples_bat) was empty. In a real-time production environment, if the percentage of swings with missing bat tracking data spiked from 1% to 15%
overnight, how would you architect an automated alert to notify the engineering team?

I would add simple health checks to continuously monitor the quality of the tracking data as it flows through the system. For example, I would track how often we see swings overall and how often we’re missing the corresponding bat-tracking information, and turn that into a clear metric like “percent of swings missing tracking data.”

This metric would be updated in near real time and broken down by useful dimensions such as game, stadium, and tracking system version so we can quickly see where issues are coming from. If the missing-data rate suddenly rises above normal levels, an alert would notify the team automatically so we can investigate before it impacts downstream analysis or reporting.

The alert would include context such as which game or venue is affected and links to relevant dashboards and recent data so the right people can quickly understand the problem and take action.  I’d also consider a validation step that checks whether key data fields are still present in the incoming feed. If something critical disappears or changes unexpectedly, the system would flag it right away. This helps ensure data quality stays high and builds trust that the analytics and insights based on this data are reliable.
# Advanced SQL Logic 
If we asked you to modify your SQL query to identify the top 3 hardest hit balls (highest exit velocity) for each Batter (rather than just their single max exit velocity), how would you approach this? Describe the logic or specific SQL functions you would use to achieve this.

I’d use a window function to rank batted-ball events per batter by exit velocity and then select the top 3. For example: ROW_NUMBER() or DENSE_RANK() over PARTITION BY batter_id ORDER BY exit_velocity_mph DESC. Then filter WHERE rn <= 3. If the output must remain one row per batter, I’d aggregate those top-3 values into an array/list using ARRAY_AGG(exit_velocity_mph ORDER BY exit_velocity_mph DESC) and slice the first three (DuckDB supports list/array aggregation), or pivot them into ev1, ev2, ev3 with conditional aggregation on the row_number. This approach is set-based, scalable, and avoids subqueries per batter.

## **Links <a id="links"></a>**

  Please feel free to reach me at gavinbwentzel@gmail.com or on linkedIn
  my profile is https://www.linkedin.com/in/gavinwentzel/
