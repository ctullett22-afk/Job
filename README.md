# Job
Job search automation 
0 8 */3 * * claude -p "$(cat ~/job-search-prompt.txt)" >> ~/job-search-log.txt
