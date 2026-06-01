# base4325import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20
EARLY_TOKEN_LIMIT = 10
SCORE_THRESHOLD = 5

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting repeat early liquidity wallets...\n")

    last_block = w3.eth.block_number

    token_first_wallets = defaultdict(list)
    wallet_scores = defaultdict(int)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                for log in logs:

                    token = log["address"]

                    from_addr = decode_address(log["topics"][1])
                    to_addr = decode_address(log["topics"][2])

                    if from_addr != ZERO:

                        if (
                            from_addr
                            not in token_first_wallets[token]
                            and len(token_first_wallets[token])
                            < EARLY_TOKEN_LIMIT
                        ):
                            token_first_wallets[token].append(
                                from_addr
                            )

                    if to_addr != ZERO:

                        if (
                            to_addr
                            not in token_first_wallets[token]
                            and len(token_first_wallets[token])
                            < EARLY_TOKEN_LIMIT
                        ):
                            token_first_wallets[token].append(
                                to_addr
                            )

                for token, wallets in token_first_wallets.items():

                    for wallet in wallets:
                        wallet_scores[wallet] += 1

                print(
                    f"\nBlocks "
                    f"{current_block - WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                for wallet, score in wallet_scores.items():

                    if score >= SCORE_THRESHOLD:

                        print("💧 Early Liquidity Wallet")
                        print("Wallet:", wallet)
                        print("Score:", score)
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
