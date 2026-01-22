# eth6
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Crowdfund {
    uint256 public goal;
    uint256 public raised;

    constructor(uint256 _goal) {
        goal = _goal;
    }

    function contribute() public payable {
        raised += msg.value;
    }
}
