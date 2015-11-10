
	$ svn log -r {2011-05-3}:{2011-05-4} | sed '/aaboelela/d' | sed '/dave/d' | sed '/---/d' | sed '/^$/d'
	$ svn co svn+ssh://aaboelela@svn.gna.org/svn/gnustep/devmodules gnustep
	$ svn resolve --accept=working filename