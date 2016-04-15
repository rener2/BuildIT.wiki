## How to change redirection to configuration php page instead of www.neti.ee  
  
Open up frontend.html (see wiki for it's location). CTRL+F for "www.neti.ee" or go to line 6396 (it's a very long line). replace "www.neti.ee" with "http://pi_ip_address" (for example "http://192.168.1.111").