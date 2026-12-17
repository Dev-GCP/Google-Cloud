# Run instructions
rest:      cd rest; npm install; node server.js          (then see client.txt)
graphql:   cd graphql; npm install; node server.js       (then see client.txt)
websocket: cd websocket; npm install; node server.js; node client.js
grpc:      pip install -r requirements.txt
           python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. user.proto
           python server.py ; python client.py
soap:      pip install -r requirements.txt; python server.py   (then see client.txt)
Needs Node.js and Python installed (neither is on this machine yet).
