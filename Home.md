Welcome to the acps_redistricting wiki!

This image displays ACPS districts intersected with Census tabblocks.  The geometry of the districts comes from OpenStreetMap.

[[https://github.com/openbrian/acps_redistricting/blob/master/papers/alexandria_db.png|alt=Alexandria District Tabblocks]]

This image adds the residential buildings (buse=1) from Alexandria GIS.

[[https://github.com/openbrian/acps_redistricting/blob/master/papers/alexandria_db_buildings.png|alt=Alexandria District Tabblocks Buildings]]

Based on census statistics and stats from the City of Alexandria on the percentage of students in each type of building (SFH, duplex, apartment, etc), randomly place about 8,000 students throughout Alexandria.  The black dots are those students.

[[https://github.com/openbrian/acps_redistricting/blob/master/papers/random_student_locations.png|alt=Random Student Locations]]

For each intersection and dead end in Alexandria map the fastest route to Charles Barrett Elementary School.  This took 21 seconds to generate using pgrouting.

[[https://github.com/openbrian/acps_redistricting/blob/master/papers/path_to_958_by_cost.png|alt=Fastest Path to Charles Barrett Elementary School]]

Find the shortest path to the nearest school.  Some of these points are middle and high schools.  I'll fix soon.

[[https://github.com/openbrian/acps_redistricting/blob/master/papers/all_districts_shortest_path.png|alt=Fastest Path to nearest school]]

I'll do this for all elementary schools to generate each student's school preference list.  Then I'll attempt to solve the Assignment problem, perhaps using the [[https://en.wikipedia.org/wiki/Hungarian_algorithm|https://en.wikipedia.org/wiki/Hungarian_algorithm]].


