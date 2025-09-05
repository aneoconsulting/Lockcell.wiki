LockCell – Wiki

Welcome to the LockCell wiki!

LockCell is a project designed to run Delta Debugging in parallel on [Armonik](https://github.com/aneoconsulting/ArmoniK?utm_source=chatgpt.com)
 – a distributed computing solution developed by Aneo Consulting
.

🎯 Goal

The goal of LockCell is to provide users with a simple and efficient way to execute Delta Debugging across multiple workers.
You only need:

A search space

A test function

LockCell takes care of distributing and orchestrating the computation in parallel on Armonik.

🚀 Features

Parallel Execution – Distributes Delta Debugging tasks over multiple workers

Scalable – Works on small or large search spaces

Minimal API – Just provide the search space and a test function

Armonik Integration – Uses Armonik to manage computation efficiently

📦 Installation

`git clone https://github.com/<your-username>/lockcell.git`
`cd lockcell`
# Follow installation instructions here

⚡ Quick Usage Example

`from lockcell import Lockcell, TestConfig, Status`

    `config = TestConfig(`
        `N=2**7,`
        `problems=[`
            `([1], 0.3),`
            `([8], 0.3),`
            `([2, 9], 0.3),`
            `([42, 40], 0.5),`
            `([118, 114, 115, 127], 0.5),`
        `],`
    `)`
    `config.set_mode("Analyse")`
    `input("press Enter to continue...")`

    `with Lockcell(`
        `endpoint="172.29.94.180:5001", config=config, environnement={"pip": ["numpy"]}`
    `) as lock:`
        `lock.run_rddmin()`
        `print("started")`
        `start = time.time()`
        `status = lock.get_status()`
        `while status != Status.COMPLETED:`
            `if status == Status.UPDATED:`
                `print(f"\nUpdate at {(time.time() - start):.2f}s ---> {lock.get_update()}")`
            `lock.update()`
            `status = lock.get_status()`
            `time.sleep(0.5)`
        `print(f"Last update at {(time.time() - start):.2f}s ---> {lock.get_update()}")`
        `res = lock.get_result()`
        `print("Full : ", res)`
        `print(config.Pb)`
        `print("valid : ", _same_elements(res, config.Pb))`

🤝 Contributing

Contributions are welcome!

📄 License

This project is released under the Apache 2 Licence – see the LICENSE
 file.