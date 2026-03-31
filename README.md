# ERC1155-Supply-Tracking
ERC1155 Supply Tracking
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC1155/extensions/ERC1155Supply.sol";

contract Supply1155 is ERC1155Supply {
    constructor() ERC1155("ipfs://example/") {}

    function mint(uint256 id, uint256 amount) public {
        _mint(msg.sender, id, amount, "");
    }
}
