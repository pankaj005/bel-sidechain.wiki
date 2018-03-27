### Getting Start

Clone the bel-sidechain code

 `$ git clone https://github.com/pankaj005/bel-sidechain.git`

Modify sidechain UI according to own requirement. To modify UI code go to public folder put UI inside public folder.

Put the modified code in a cloud (ex. git, google drive, s3 etc).

Create the application in Belrium Mainchain and provide the modified code URL to application, So that sidechain can install and deployed into the your Mainchain network.
After install and launch the application (Sidechain), you can access it at `http://<YOUR_DOMAIN>/dapps/<applicationId>`

Use `bel-cli` to create sidechain genesisBlock.