Bogus.CLI provides several commands to generate realistic fake data directly from the terminal. Below is an overview of the available commands and their functions.

# list-locales

Displays a list of all available locales that can be used to generate data. Useful for checking which languages and regional data formats are supported.

```bash
bogus list-locales
```

# list-datasets

Lists all available datasets, such as `person`, `internet`, `date`, and more. These datasets define the types of data you can generate.

```bash
bogus list-datasets
```

# dataset

The most powerful and flexible command, allowing you to generate various types of fake data. You can specify datasets and properties, and even customize data generation with parameters.

```bash
bogus dataset <category>.<property>(param1=value1, param2=value2)
```

Examples:

- Generate random names:

```bash
bogus dataset person.fullname
```

- Generate emails with a custom domain:

```bash
bogus dataset internet.email(domain="example.com")
```

- Generate past dates within the last year:

```bash
bogus dataset date.past(years=1)
```

For a detailed explanation of all dataset options and their parameters, visit the [[Dataset Command](https://chatgpt.com/c/dataset.md)](dataset.md) page.

---

Explore each command in depth by clicking the links above, and start generating realistic data quickly and efficiently!