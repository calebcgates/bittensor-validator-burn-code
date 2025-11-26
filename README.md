# Running the burn code

Update values with your wallet name, subnet netuid and target burn uid

pm2 start burn.py --name burn --interpreter python3 -- run --netuid XX --subtensor.network finney --wallet.name snXX_validator --wallet.hotkey snXX_validator_hotkey --target_uid XXX
