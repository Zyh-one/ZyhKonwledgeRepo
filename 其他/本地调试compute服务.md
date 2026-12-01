
cd /home/cambricon/CambriconRepo/paas/devplatform
bash <(sed '/svc\/compute-server/d' debug/portforward.sh)


cd /home/cambricon/CambriconRepo/paas/dpback2/devplatform-2/api
CONFIG_FILE=/home/cambricon/CambriconRepo/paas/devplatform/debug/config.yaml \
  ./build/amd64/api compute-server --host=127.0.0.1 --port=18890 --write-timeout=0 --read-timeout=0


cd /home/cambricon/CambriconRepo/paas/dpback2/devplatform-2/webapp/caip
yarn start:paas


cd /home/cambricon/CambriconRepo/paas/dpback2/devplatform-2/api && make build GOFLAGS=