# Crea Exchange Tools

### notify
Execute a script when detect account balance movement

```bash
$ crea-ex notify [OPTIONS] <username>
```
##### Options
 - `-b, --block`: Scan since block.
 - `-i, --only-inputs`: Notify only inputs transactions.
 - `-s, --script <script>`: Command to execute.

### Arguments received in notification

* `block_height`: Block height where transaction is detected.
* `block_hash`: Block hash where transaction is detected.
* `tx_hash`: Transaction hash where operation is detected.
* `from`: Sender account of transfer operation.
* `to`: Destiny account of transfer operation.
* `amount`: Amount transferred in smallest unit.
* `symbol`: Asset symbol of amount transferred.
* `memo`: Message attached on transaction. The exchanges should ask their users to indicate in this field a text which can only be identified for an entry of funds.