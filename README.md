# TIP20Factory.sol-NFT-style-deployment-
TIP20 Token Factory with NFT-style deployment
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "./TIP20.sol";

contract TIP20FactoryNFT {
    uint256 public tokenIdCounter;
    mapping(uint256 => address) public tokenById;
    mapping(address => uint256) public idByToken;

    event TokenDeployed(uint256 indexed tokenId, address tokenAddress, string name, string symbol);

    function deployTIP20(string memory name, string memory symbol, uint256 supply) external {
        TIP20 token = new TIP20(name, symbol, supply, msg.sender);
        tokenIdCounter++;
        tokenById[tokenIdCounter] = address(token);
        idByToken[address(token)] = tokenIdCounter;

        emit TokenDeployed(tokenIdCounter, address(token), name, symbol);
    }

    function getTokenById(uint256 tokenId) external view returns (address) {
        return tokenById[tokenId];
    }

    function getIdByToken(address tokenAddress) external view returns (uint256) {
        return idByToken[tokenAddress];
    }
}
