# 概念
1. ^ 符號代表什麼意思(2個)
1. $ 符號代表什麼意思
1. . 符號代表什麼意思
1. 如何將特殊字元回歸意思
1. 字串樣板大小寫是否一樣
1. preg_match("/c[aeiou]t/", "I cut my hand");  代表什麼意思
1. 在字元分類中 - 代表什麼意思

# true or false
1. preg_match("/^cow/", "Dave was a cowhand"); 
1. preg_match("/^cow/", "cowabunga!"); 
1. preg_match("/cow$/", "Dave was a cowhand");
1. preg_match("/cow$/", "Don't have a cow");
1. preg_match("/c.t/", "cat");
1. preg_match("/c.t/", "cut");
1. preg_match("/c.t/", "c t");
1. preg_match("/c.t/", "bat");
1. preg_match("/c.t/", "ct");
1. preg_match("/$5.00/", "Your bill is $5.00 exaclty"); 讓這句變成 true
1. preg_match("/c[aeiou]t/", "I cut my hand");
1. preg_match("/c[aeiou]t/", "This crusty cat");
1. preg_match("/c[aeiou]t/", "What cart?");
1. preg_match("/c[aeiou]t/", "14ct gold");
1. preg_match("/c[^aeiou]t/", "I cut my hand");
1. preg_match("/c[^aeiou]t/", "Reboot chthon");
1. preg_match("/c[^aeiou]t/", "14ct gold");
1. preg_match("/[0-9]%/", "we are 25% complete");
1. preg_match("/[0123456789]%/", "we are 25% complete");
1. preg_match("/[a-z]t/", "11th");
1. preg_match("/[a-z]t/", "cat");
1. preg_match("/[a-z]%/", "PIT");
1. preg_match("/[a-zA-Z]!/", "11!");
1. preg_match("/[a-zA-Z]!/", "stop");
