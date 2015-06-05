
RESTFUL

 * input: POST JSON String $req
 * output: JSON String $resp


format: 
 * $resp['h'] - header. key/value array, for response headers information
  * $resp['h']['ret'] - error number. 0 for succ, others means error. error code is predefined in both js & php

 * $resp['b'] - body. array, for response information. could be an array of [] or {}