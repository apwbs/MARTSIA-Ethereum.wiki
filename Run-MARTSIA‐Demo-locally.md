- [Set the environment](#set-the-environment)
- [Initialize the MARTSIA-Demo application](#initialize-the-martsia-demo-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Set the environment
After deploying the contract, move to the `MARTSIA-Demo/src` folder and open the .env file with a text editor as follows
```terminal
edo@docker-container:/MARTSIA-Demo/src#:~$ nano .env
```
(The container comes endowed with `nano`, but feel free to install alternative IDEs of your choice).
Below, you can find a default example of which entries the file must contain:
```python
# Smart Contract Address
CONTRACT_ADDRESS_MARTSIA="<smart_contract_address>"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="<common_name>"

# Fill in the following names, addresses and keys
AUTHORITY1_NAME="<name1>"
AUTHORITY1_ADDRESS="<address1>"
AUTHORITY1_PRIVATEKEY="<key1>"

AUTHORITY2_NAME="<name2>"
AUTHORITY2_ADDRESS="<address2>"
AUTHORITY2_PRIVATEKEY="<key2>"

AUTHORITY3_NAME="<name3>"
AUTHORITY3_ADDRESS="<address3>"
AUTHORITY3_PRIVATEKEY="<key3>"

AUTHORITY4_NAME="<name4>"
AUTHORITY4_ADDRESS="<address4>"
AUTHORITY4_PRIVATEKEY="<key4>"

CERTIFIER_ADDRESS="<address5>"
CERTIFIER_PRIVATEKEY="<key5>"

# Add addresses and private keys of the actors involved in your run below (change the actor names, if need be)
MANUFACTURER_ADDRESS="<address6>"
MANUFACTURER_PRIVATEKEY="<key6>"

INTERNATIONAL_SUPPLIER_ADDRESS="<address7>"
INTERNATIONAL_SUPPLIER_PRIVATEKEY="<key7>"

NATIONAL_CUSTOMS_ADDRESS="<address8>"
NATIONAL_CUSTOMS_PRIVATEKEY="<key8>"

INTERNATIONAL_CUSTOMS_ADDRESS="<address9>"
INTERNATIONAL_CUSTOMS_PRIVATEKEY="<key9>"

INTERNATIONAL_CARRIER_ADDRESS="<address10>"
INTERNATIONAL_CARRIER_PRIVATEKEY="<key10>"
```
Here we have the association between private keys and addresses to the core components of MARTSIA and its actors (please find more information about their functionalities on the [MARTSIA conference paper](https://arxiv.org/abs/2303.17977) and on the [MARTSIA extended paper](https://arxiv.org/abs/2308.03791)).

The constants associated with the actors are all in the form `<ACTOR>_ADDRESS` and `<ACTOR>_PRIVATEKEY`.

**Notice** that the private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

By default, the file should appear as follows
```python
# Smart Contract Address
CONTRACT_ADDRESS_MARTSIA="0x3D163a2e9AbD5142FB118C44204e9556d1a61C19"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="DI-Sapienza"

# Names, addresses and keys
AUTHORITY1_NAME="AUTH1"
AUTHORITY1_ADDRESS="0x990B35b0946844c93A5cCdB2Cf2E1bCCE775b973"
AUTHORITY1_PRIVATEKEY="0x82edae5058787369345860519751063348d9e2f096c4900c41d4953b3158d024"

AUTHORITY2_NAME="AUTH2"
AUTHORITY2_ADDRESS="0xf7a75671d5c56e470Ef40306A0ca1E8dECd7FbF7"
AUTHORITY2_PRIVATEKEY="0x0a59677ac470f0ca51722be4515f195a20cc72d4ec31fa456956cd3b46da763f"

AUTHORITY3_NAME="AUTH3"
AUTHORITY3_ADDRESS="0x76Dd4d87d2147a076B065342D7610Fe3A55Cd248"
AUTHORITY3_PRIVATEKEY="0xf3ab959c7e4d6803eb9783349f52e89c17546f3d9fae5d054d141bce728540ef"

AUTHORITY4_NAME="AUTH4"
AUTHORITY4_ADDRESS="0x3ca857e3e6C6d7F68944C6FE7EBa6fE28D5ba1aa"
AUTHORITY4_PRIVATEKEY="0x266e685c4d12ba5549553f1c33ac41f524104ed002c9b99dcf62bcc582d120e8"

CERTIFIER_ADDRESS="0x4f21892f99a0bEC105A6c130c7B0D5613C117A11"
CERTIFIER_PRIVATEKEY="0x0118552def9b0b3b1963d644bf7dd57456f9ae9597c227de2e1d3ba1a3fd2e74"

# Addresses and private keys of the actors involved in your run below (change the actor names, if need be)
MANUFACTURER_ADDRESS="0x7364cc4E7F136a16a7c38DE7205B7A5b18f17258"
MANUFACTURER_PRIVATEKEY="0x2e78ccaac0156ec23652b710c05e3076de558a12addbeb6949817b93c557e857"

INTERNATIONAL_SUPPLIER_ADDRESS="0xa5B6B3729Cf8f377EF6F97d87C49661b36Ed02bB"
INTERNATIONAL_SUPPLIER_PRIVATEKEY="0x4f81120a31e3acb68d87b242dd0076247e83d08d85cc97b1b8c395ffda9bc43d"

NATIONAL_CUSTOMS_ADDRESS="0xb885E5701a3A4714799eE906f4Aa7C297f16D90a"
NATIONAL_CUSTOMS_PRIVATEKEY="0xc0df5489a93d9d82a624a789e70fd00fa2c15b4187102a4494d4a2b65b243531"

INTERNATIONAL_CUSTOMS_ADDRESS="0x0882271d553738aB2b238F7a95fa7Ce0DE171EF5"
INTERNATIONAL_CUSTOMS_PRIVATEKEY="0xb1f87da1bf859936ce7baebc40a8cd309c13eaef22769538510e6ea0a5b64a61"

INTERNATIONAL_CARRIER_ADDRESS="0xaA799c5cF973b4efe8386D4AcEfdAa2BF8e76Ab3"
INTERNATIONAL_CARRIER_PRIVATEKEY="0x79b5e533324a3a7273616c4586959d9fc78723c1036e86ca1a9c3aaaef6953e2"
```
These pre-built addresses and private keys are from the accounts generated within the Ganache workspace from the Mnemonic of the [simplified start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

If you choose the [simplified start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), it should already be ready to run with the right accounts from Ganache. The only difference should be the value of the parameter "CONTRACT_ADDRESS_MARTSIA". 

On the other hand, if you choose the [standard start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), you need to modify the file and provide for each role a configuration address/key pair from Ganache. In Ganache, the addresses are in clear and the associated private keys can be found by clicking on the key icons to the right. This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!

Here, if you want, you can customize the system, for example change the number of Authorities or the actors.

If you chose another "Common Name" during the [generation of the SSL Certificates for the server](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#generate-the-ssl-certificates), you need to change the value of the "SERVER_SNI_HOSTNAME" parameter.

To conclude, move to the `MARTSIA-Demo/sh_files` within your container and run
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh db_and_IPFS.sh
``` 
In this manner, we create the auxiliary relational tables to store temporary data (yellow pages, seeds, RSA private keys, etc.) and we start IPFS.

Let this service instance run on its own.

If you ever wish to reset all the auxiliary relational tables to start from scratch you can run the following command
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh reset_db.sh
```

## Initialize the MARTSIA-Demo application

Every time you wish to play with MARTSIA, a terminal with the container instance up and running is necessary.
If you do not have any opened container, neither IPFS, execute this command and **perform the actions above**:
```terminal
edo@ubuntu-home:~$ docker start martsia_ethereum_container && docker attach martsia_ethereum_container
```
If you encounter a permission error, re-run
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```
or create a Docker group to solve the problem once and for all following [this Docker documentation](https://docs.docker.com/engine/install/linux-postinstall/).

**NOTE**: If you closed Ganache, you also need to restart it and keep the Ganache console and its GUI open. Within a default terminal, navigate to the Ganache folder and run
```terminal
edo@ubuntu-home:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract) and open the [previously created workspace](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

Then, run a new Docker instance with
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```

You can find the following set of default roles in `MARTSIA-Demo/json_files/roles.json`:
```json
{
    "MANUFACTURER": "MANUFACTURER@AUTH1",
    "INTERNATIONAL_SUPPLIER": ["INTERNATIONAL@AUTH2", "SUPPLIER@AUTH3", "SUPPLIER@AUTH4"],
    "NATIONAL_CUSTOMS": ["CUSTOMS@AUTH1", "CUSTOMS@AUTH4"],
    "INTERNATIONAL_CUSTOMS": ["CUSTOMS@AUTH1", "INTERNATIONAL@AUTH2"],
    "INTERNATIONAL_CARRIER": ["INTERNATIONAL@AUTH3", "CARRIER@AUTH2"]
}
```
If you defined in the `.env` file different actors or you want to change these attributes, feel free to edit this file.

To initialize MARTSIA using a custom metadata file (say, `$CUSTOM_FILE`), within the Docker container, run the following command from the `MARTSIA-Demo/sh_files` folder

```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh certifications.sh --input $CUSTOM_FILE
```

For example, we initialize MARTSIA using the `roles.json` file in the `MARTSIA-Demo/json_files` folder

```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh certifications.sh --input ../json_files/roles.json
```

This command stores on chain the necessary metadata about all the Readers, including their attributes and blockchain addresses.

The registration of the actors’ metadata triggers the start of a new process instance. You should read among the output lines something like the following
```
process instance id: 14925635490112570688
```
The process instance identifier will be automatically added to the `MARTSIA-Demo/src/.env` file.

## Initializing Authorities

### Method 1: Multiple Consoles

To initialize the Authorities, move to `MARTSIA-Demo/sh_files` from a regular console (not inside the container) and execute the following command:

```terminal
edo@ubuntu-home/MARTSIA-Demo/sh_files:~$ bash authorities.sh
```

This script will start "n" consoles, depending on how many Authorities there are. At the end of this operation, all the Authorities will be initialized and ready to answer requests for partial decryption keys from the actors.

You should see the Authority servers up and running, listening for partial decryption key requests like this (the IP could be different):

```
[STARTING] server is starting...
[LISTENING] Server is listening on 192.168.1.21
```
You should leave the consoles in IDLE.


### Method 2: Single Console

Alternatively, you can start all Authorities within a single console:

1. Open a new Docker instance:
   ```terminal
   edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
   ```
2. Change directory:
   ```terminal
   edo@docker-container:#:~$ cd /MARTSIA-Demo/sh_files
   ```
3. Run the alternative script:
   ```terminal
   edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh authorities_Single_Console.sh
   ```

This method keeps all Authority processes within a single console instead of opening multiple terminal instances. Also in this case, you should leave the console in IDLE.

## Document ciphering
The text documents or binary files to be encrypted must be saved into a folder (from now on, `$PATH_TO_INPUTFILES_FOLDER`). In this example, we use the `MARTSIA-Demo/input_files` folder, where four example items are preloaded (`export_document_slice1.pdf`, `export_document_slice2.pdf`, `export_document_slice3.pdf` and `export_document_slice4.pdf`).

A set of default policies to access the items is saved in the `MARTSIA-Demo/json_files/policies.json` file:
```json
{
    "export_document_slice1.pdf": "(CUSTOMS@AUTH1 or ((SUPPLIER@AUTH3 and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1 or (CARRIER@AUTH2 and INTERNATIONAL@AUTH3)))",
    "export_document_slice2.pdf": "(CUSTOMS@AUTH1 or (SUPPLIER@AUTH4 and INTERNATIONAL@AUTH2))",
    "export_document_slice3.pdf": "((SUPPLIER@2+ and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1)",
    "export_document_slice4.pdf": "(CUSTOMS@AUTH1 or ((SUPPLIER@AUTH3 and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1))"
}

```
You can write your own policies, but they must be in a `.json` format, structured like the lines above (one policy per filename, which we assume to be unique). More details about the syntax can be found in [this paper](https://arxiv.org/abs/2303.17977). We shall refer to the policy file as `$POLICIES_FILE`.


To retrieve the necessary public parameters for the encryption phase and to encrypt the files, run the following command from a Docker instance within `MARTSIA-Demo/sh_files`
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh cipher.sh --sender_name $SENDER_NAME --input $PATH_TO_INPUTFILES_FOLDER --policies $POLICIES_FILE
``` 
For example, we make the "INTERNATIONAL_SUPPLIER" actor request the encryption of all files in `../input_files/` with the `../json_files/policies.json` policies with the following command 
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh cipher.sh --sender_name INTERNATIONAL_SUPPLIER --input ../input_files/ --policies ../json_files/policies.json
```
In the terminal where the "INTERNATIONAL_SUPPLIER" is running you can see the id's associated to every file (in the MARTSIA context, _slices_), along with the message id, the IPFS hash and the transaction hash. For example:
```
slice id export_document_slice1.pdf: 10965784126362483592
slice id export_document_slice2.pdf: 11205656448068653371
slice id export_document_slice3.pdf: 15419486383036832529
slice id export_document_slice4.pdf: 14387292692100591537
message id: 10136057625040568760
ipfs hash: QmTZGG1upERrfc2zFENB3LsSmnmjx9vTFehGFwNU3z5BEp
tx_hash: 0x835e3b46d75ea6cebb695d01a308837691a4dbf01cef922bae8e62aad25d94d9
```
If you wish, you can keep somewhere the message ID (henceforth, `$MESSAGE_ID`) and the slice IDs (henceforth, `$SLICE_ID)` to decipher the documents later. Alternatively, a simpler method for deciphering will be explained later.

If you want to see the encrypted document stored on IPFS, from within a terminal that has an open container, run the following command
```terminal
edo@docker-container:~$ ipfs cat $IPFS_HASH
```
Where `$IPFS_HASH` is the value ipfs hash from the last script.
For example: `ipfs cat QmTZGG1upERrfc2zFENB3LsSmnmjx9vTFehGFwNU3z5BEp`.

It is absolutely incomprehensible, isn't it?


## Access to data
This last step can be seen as two separated phases. First, the Reader asks each Authority for the portion of the final decryption key (partial decryption key) that they are responsible for generating. In the second phase, the Reader merges all the partial keys to create the final decryption key, enabling access to the documents. To simplify these steps we merged them together in a single command.

 To read the decrypted data, if needed, open a new Docker instance with 
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```

Move to `MARTSIA-Demo/sh_files` and run
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh decipher.sh --message_id $MESSAGE_ID --slice_id $SLICE_ID --requester_name $READER_NAME --output_folder $PATH_TO_OUTPUT_FOLDER
```
`$MESSAGE_ID` is the identifier of the message and `$SLICE_ID` the item you wish to inspect. As mentioned earlier, for simplicity, in this demo, the `$MESSAGE_ID` can be specified either with the numeric identifier itself or directly as the string "last_message_id". The `$SLICE_ID` instead can be provided again as numeric identifier, as "sliceX" where X is the slice number or directly by the name of the file encrypted. `$READER_NAME` instead is the name of the Reader who is performing the action.

For example 
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh decipher.sh --message_id last_message_id --slice_id slice1 --requester_name MANUFACTURER --output_folder ../output_files/
```
If the policy allows it, you will see the requested item in clear in the output folder you specified. 

That’s it. Have fun!