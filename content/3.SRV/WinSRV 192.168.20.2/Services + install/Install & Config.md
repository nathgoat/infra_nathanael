Sur l'AD
Installation du service d'AC 

Suivre la procédure d'installation :
![[Pasted image 20251212114444.png]]
AC d'entreprise
![[Pasted image 20251212114758.png]]
Sélectionner "racine"
![[Pasted image 20251212114949.png]]
Puis clé privée
![[Pasted image 20251212115004.png]]
Choix du chiffrement : RSA SHA256 2048
![[Pasted image 20251212115027.png]]
Name : BTS-CA 
![[Pasted image 20251212115059.png]]
Suivre les étapes jusqu'à "Configuration"
![[Pasted image 20251212115149.png]]
Le service AC est lancé. 

[Win+R] = certtmpl.msc 
	Il faut aller dupliquer le serveur web et crée une cert. HTTPS-Web-BTS check settings dupli
		Version + 2016 server
		Name HTTPS-Web-BTS (+5ans)
![[Pasted image 20251212120516.png]]
Venir ADD le cert. dans le panel d'Autorité de certification
![[Pasted image 20251212121626.png]]