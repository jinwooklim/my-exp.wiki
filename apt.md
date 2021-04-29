Reference : [https://askubuntu.com/questions/601/the-following-packages-have-been-kept-back-why-and-how-do-i-solve-it](https://askubuntu.com/questions/601/the-following-packages-have-been-kept-back-why-and-how-do-i-solve-it)

## Question
“The following packages have been kept back:” Why and how do I solve it?  

## Solution
### Recommend
* Cautious Solution 1. : `sudo apt-get --with-new-pkgs upgrade`
* Cautious Solution 2. : `sudo apt-get install <list of packages kept back>`

### Not recommend
* Aggressive Solution : `sudo apt-get dist-upgrade`
