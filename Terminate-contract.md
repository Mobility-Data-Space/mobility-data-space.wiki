### Terminate Contract via Frontend

Now both the provider and the consumer have the option of terminating an existing contract. To initiate a termination, simply click on an existing contract in the Contracts area, regardless of whether it is Providing or Consuming, and the red button at the bottom left of the Contract detail view. Please be sure that you want to terminate the contract, because this process is irreversible and a new contract would have to be negotiated if a contract was terminated by mistake.

![Bild3](https://github.com/user-attachments/assets/a06e029c-3531-41dd-bafb-530a7e124d00)

As soon as the Terminate button is clicked, a new dialog appears as a pop-up in which the reason for termination must be specified, as well as a detailed description. In addition, a checkbox must be ticked to confirm that you are aware of the consequences of terminating the contract. At this point, the contract has not yet been terminated, only when all the required fields have been filled in and then Terminate button has been clicked again at the bottom right of this dialog, the terminate-process will be triggered inevitably.

![Bild4](https://github.com/user-attachments/assets/9e03203b-a77e-4f69-b174-3fcbb21a4248)

If a contract has been terminated, regardless of from which side, each side can see this very clearly in the Contracts area by the status "Terminated" and the red icon.
For this purpose, there is also a separate sub-area in the Contracts area via the "Terminated Contracts" tab, which only lists terminated contracts.

![Bild5](https://github.com/user-attachments/assets/641277aa-31eb-41fb-bf35-8d33ab0bb691)

By clicking on a terminated contract in the Contracts area, you can also see what the other side has entered in the termination details area, i.e. why the contract was terminated and by whom. In addition, a timestamp is provided when the contract was terminated.

![Bild6](https://github.com/user-attachments/assets/b4ffc797-184d-4dfe-a7c8-37466f9e8c40)

**Note:** Only MDS connectors (from the MDS 2.2 version) support the functionality of terminating contracts on both sides. If the other connector does not know the functionality of terminating contracts and you nevertheless trigger a contract termination because you use a MDS Connector, the contract is terminated on your side and the other side will ignore the message to terminate the contract, which means that the status of the contract shows as still active in their Connector while being terminated on your side. 

### Terminate Contract via API

Please use the `API-Wrapper/Contract Agreement/Terminate Contract` request from the [Postman collection](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data-via-API#postman-collection) 
