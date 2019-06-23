# POST - json-rpc 응답형태입니다.

- eth_getBlockByHash : Returns information about a block by hash.
- eth_getTransactionByHash : Returns the information about a transaction requested by transaction hash.
- eth_blockNumber : Returns the number of most recent block.
- eth_getBalance : Returns the balance of the account of given address.
- eth_gasPrice : Returns the current price per gas in wei.
- eth_sendRawTransaction : Creates new message call transaction or a contract creation for signed transactions.
- eth_getTransactionCount : Returns the number of transactions send from a address.
- eth_call : Executes a new message call immediately without creating a transaction on the block chain
- eth_estimateGas : the amount of gas used
- eth_getBlockByNumber : 블럭번호로 검색
- net_version : 현재 버전 리턴(0x0, 마이이더월렛v4 지원용)
- eth_getCode : 메타마스크 지원용,가스리밋계산같은곳에서 사용
- net_listening : 클래식마이이더 지원용, 헬스체크용 api
- web3_clientVersion : 현재 노드의 버전을 리턴, 에메랄드 지갑등에서 사용
- eth_chainId : 응답 -> {"jsonrpc":"2.0", "id": 83 ,"result":"0x797e"}

# 사용예제
- 호출예제
curl -H "Content-Type: application/json" -X POST https://api.esn.gonspool.com -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":83}' 
- 응답예제
{"jsonrpc":"2.0", "id": 83 ,"result":"0x1fae9f"}

#
명령어에대한 자세한 설명은 https://github.com/ethereum/wiki/wiki/JSON-RPC 을 참조하세요

