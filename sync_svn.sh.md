cd ../../..

cd svncopy/server

svn update

cd ../..

cp svncopy/server/* -r ProjBD/

cd ProjBD/

svn status | grep '\?' | awk '{print $2}' | grep '.py'      | xargs svn add

svn status | grep '\?' | awk '{print $2}' | grep '.csv'     | xargs svn add

svn status | grep '\?' | awk '{print $2}' | grep '.cs'      | xargs svn add

svn status | grep '\?' | awk '{print $2}' | grep '.stub'    | xargs svn add

svn commit -m "scripted auto commit"

cd ..

cd ProjBD/api/client/BD_Network

svn update

svn commit -m "scripted auto commit"

