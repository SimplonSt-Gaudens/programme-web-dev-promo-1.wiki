"licorne" : j'aime les licornes => vrai
"ragondin" : j'aime les licornes => faux     

(ou) "licorne|ragondin" : j'aime les licornes => vrai   

(commence par) "^j" : j'aime les licornes => vrai
(commence par) "^s" : j'aime les licornes => faux   

(finit par) "s$" : j'aime les licornes => vrai
(finit par) "j$" : j'aime les licornes => faux    

(au moins un caractère au choix) #[aeiouy]# : j'aime les licornes => vrai
(au moins un caractère au choix) #lic[aeiouy]rnes# : j'aime les licornes => vrai
(au moins un caractère au choix) #[zxwb]# : j'aime les licornes => faux   
    

