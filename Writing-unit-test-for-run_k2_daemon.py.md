In order to write unit test for run_k2_daemon.py, we need to divide the functions into smaller private functions.

for example, Craig suggests we should divide def controller into four smaller private functions:

1. Get -> spotseeker API (has_k2 = True)
(Input: url
Output: spotseeker JSON)

2. Get -> k2 API
(Input: k2 URL
Output: k2 JSON)

3. Update spots
(Input: spotseeker JSON, k2 JSON
Output: list of spots to update)

4. Put spots
(Input: list of spot data
Output: status code, error info)

The goal of unit test:
1. make successful put request
2. server responds 
3. assert status_code is correct
4. assert response content is correct
   