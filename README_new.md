During runtime, copy the configurations in the repository to scaarab-infra:
cp /tmp/mluo30/home/scarab/lab4exp.json \
   /tmp/mluo30/home/scarab-infra/json/lab4exp.json

cd /tmp/mluo30/home/scarab-infra
export SCI_ALLOW_SCARAB_CURRENT=1
./sci --sim lab4exp
