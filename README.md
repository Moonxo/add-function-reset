# add-function-reset
function resetMyGarage() external override {
        delete garages[msg.sender];
    }
