# Overview

`SpreadORM` is a TypeScript library designed to interact with Google Sheets in a manner similar to an Object-Relational Mapper (ORM). It simplifies fetching, filtering, sorting, and manipulating data from Google Sheets.

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [API Reference](#api-reference)
    - [SheetOptions](#sheetoptions)
    - [WhereClause](#whereclause)
    - [OrderByClause](#orderbyclause)
    - [Methods](#methods)
5. [Usage Examples](#usage-examples)
    - [Basic Example](#basic-example)
    - [Advanced Queries](#advanced-queries)
    - [Error Handling](#error-handling)
6. [Configuration](#configuration)
    - [Caching](#caching)
7. [Contribution Guide](#contribution-guide)
8. [License](#license)
9. [FAQs](#faqs)

---

## Introduction

`SpreadORM` provides a straightforward way to interact with Google Sheets, enabling you to perform operations typically associated with database interactions. It abstracts the complexity of data retrieval and manipulation, allowing you to focus on your application's logic.

## Installation

To use `SpreadORM`, you'll need to install the `spreadorm` library. Ensure you have TypeScript set up in your project.

```bash
npm install spreadorm
```

## Quick Start

Here's a quick overview of how to get started with `SpreadORM`.

1. **Create an Instance:**

    ```typescript
    import { SpreadORM } from 'spreadorm';

    const orm = new SpreadORM<MyDataType>('your-google-sheet-id');
    ```

2. **Fetch Data:**

    ```typescript
    const results = await orm.findMany({ where: { status: 'active' }, limit: 10 });
    ```

3. **Handle Results:**

    ```typescript
    results.forEach((result) => console.log(result));
    ```

## API Reference

### `SheetOptions`

Options for querying the sheet:

```typescript
type SheetOptions<T> = {
    where?: WhereClause<T>;
    select?: (keyof T)[];
    orderBy?: OrderByClause<T> | OrderByClause<T>[];
    limit?: number;
    offset?: number;
};
```

### `ParseOptions`

Options for parsing data:

```typescript
type ParseOptions = {
    skipEmptyLines?: boolean;
    transformHeader?: (header: string) => string;
    delimiter?: string;
};
```

### `CacheOptions`

Options for caching data:

```typescript
type CacheOptions = {
    duration?: number;
    enabled?: boolean;
};
```

### `WhereClause`

Defines conditions for filtering rows:

```typescript
type WhereClause<T> = {
    [K in keyof T]?: T[K] | WhereOperators<T[K]>;
};
```

### `WhereOperators`

Defines operators for filtering rows:

```typescript
type WhereOperators<T> = {
    eq?: T;
    ne?: T;
    gt?: T;
    gte?: T;
    lt?: T;
    lte?: T;
    contains?: string;
    startsWith?: string;
    endsWith?: string;
    in?: T[];
    notIn?: T[];
};
```

### `OrderByClause`

Defines sorting order:

```typescript
type OrderByClause<T> = {
    key: keyof T;
    order: 'asc' | 'desc';
};
```

### Methods

#### `findMany(options?: SheetOptions<T>): Promise<T[]>`

Fetches multiple rows based on options. Options include filtering, sorting, and pagination.

#### `findUnique(options?: SheetOptions<T>): Promise<Partial<T> | null>`

Finds a unique row. Throws an error if multiple rows match the criteria.

#### `findFirst(options?: SheetOptions<T>): Promise<Partial<T> | null>`

Finds the first row that matches the criteria.

#### `findLast(options?: SheetOptions<T>): Promise<Partial<T> | null>`

Finds the last row that matches the criteria.

#### `count(options?: SheetOptions<T>): Promise<number>`

Counts the number of rows matching the criteria.

#### `getCacheStatus: { enabled: boolean; valid: boolean; lastFetchTime: number | null; }`

Returns the cache status of the instance.

#### `configureCaching(options: CacheOptions): void`

Updates cache settings.

#### `reset(): Promise<void>`

Resets the internal cache to force a fresh fetch.

## Usage Examples

### Basic Example

```typescript
const orm = new SpreadORM<MyDataType>('your-sheet-id');

async function getActiveUsers() {
    const users = await orm.findMany({
        select: ['name', 'email'],
        where: { status: 'active' },
        limit: 5,
    });
    console.log(users);
}

getActiveUsers();
```

### Advanced Queries

```typescript
async function getFilteredData() {
    const data = await orm.findMany({
        where: { age: { gte: 18 }, status: 'active' },
        orderBy: { key: 'createdAt', order: 'desc' },
        select: ['name', 'age', 'status'],
        limit: 10,
        offset: 0,
    });
    console.log(data);
}

getFilteredData();
```

## Configuration

### Caching

`SpreadORM` caches data to minimize fetches. You can configure the cache duration in milliseconds when creating an instance:

```typescript
const orm = new SpreadORM<MyDataType>('your-sheet-id', {
    cache: {
        enabled: false,
        duration: 10 * 60 * 1000, // Cache for 10 minutes
    },
});
```

### Parsing Options

`SpreadORM` can parse CSV data into JSON objects. You can configure the delimiter and whether to skip empty lines when creating an instance:

```typescript
const orm = new SpreadORM<MyDataType>('your-sheet-id', {
    parseOptions: {
        skipEmptyLines: true,
        transformHeader: (header) => header.trim(),
        delimiter: ',',
    },
});
```

## Contribution Guide

We welcome contributions to `SpreadORM`!

1. **Fork the Repository**
2. **Create a Feature Branch**
3. **Make Your Changes**
4. **Submit a Pull Request**

Please refer to the [CONTRIBUTING](https://github.com/pyyupsk/spreadorm/blob/main/CONTRIBUTING.md) file for more details.

## License

`SpreadORM` is licensed under the MIT License. See the [LICENSE](https://github.com/pyyupsk/spreadorm/blob/main/LICENSE) file for more details.

## FAQs

### General

**Q: What is `SpreadORM`?**  
A: `SpreadORM` is a TypeScript library that provides an ORM-like interface for interacting with Google Sheets. It simplifies data retrieval, filtering, sorting, and manipulation.

**Q: How does `SpreadORM` fetch data from Google Sheets?**  
A: `SpreadORM` fetches data from Google Sheets in CSV format using the Google Sheets API. It parses the CSV data into JSON objects for easy manipulation.

### Setup and Configuration

**Q: What version of TypeScript is required?**  
A: `SpreadORM` is compatible with TypeScript 4.1.0 and above. Ensure you have a compatible version of TypeScript in your project.

**Q: Can I use `SpreadORM` in a non-TypeScript project?**  
A: `SpreadORM` is written in TypeScript, but you can use it in JavaScript projects by compiling the TypeScript code to JavaScript. However, using TypeScript provides better type safety and autocompletion.

**Q: How do I handle authentication with Google Sheets?**  
A: `SpreadORM` assumes public access to the Google Sheet. For private sheets, you’ll need to handle Google Sheets API authentication separately and modify the fetch URL to include the appropriate API key or OAuth token.

### Data Handling

**Q: What data formats are supported?**  
A: `SpreadORM` supports data in CSV format as provided by Google Sheets. It converts CSV data to JSON objects for processing.

**Q: What happens if my Google Sheet contains empty rows or columns?**  
A: `SpreadORM` filters out empty rows based on non-empty values. Columns are treated as optional, and missing values are handled gracefully.

**Q: How can I ensure my sheet's data is properly typed?**  
A: Define TypeScript interfaces that match the structure of your Google Sheet data. Ensure that your sheet's headers correspond to the properties of the interface.

### Usage

**Q: What should I do if `findMany` returns unexpected results?**  
A: Check your filtering and sorting options to ensure they match your data's structure and expected values. Also, verify that the Google Sheet data is correctly formatted.

**Q: Can I use `SpreadORM` with multiple Google Sheets?**  
A: Yes, you can create multiple instances of `SpreadORM` with different sheet IDs. Each instance operates independently, allowing you to interact with multiple sheets.

**Q: How do I handle large datasets efficiently?**  
A: Use pagination with the `limit` and `offset` options to handle large datasets in smaller chunks. This approach helps manage memory and improves performance.

**Q: Why am I getting a caching error?**  
A: Ensure that the cache duration is set correctly and that the data source has not been updated unexpectedly. You can force a fresh fetch by calling the `reset()` method.

### Error Handling

**Q: What should I do if I encounter a fetch error?**  
A: Check your network connection and verify that the Google Sheet URL is correct. Also, ensure that the sheet is accessible and not restricted.

**Q: How do I troubleshoot a `findUnique` error indicating multiple results?**  
A: Ensure that the filter criteria used in `findUnique` are specific enough to return a single row. If the criteria are too broad, consider using `findMany` and manually handling potential duplicates.

**Q: Can I extend or modify `SpreadORM` functionality?**  
A: Yes, you can extend `SpreadORM` by creating subclasses or utility functions. For custom functionality, consider modifying or wrapping existing methods to suit your needs.

### Advanced Topics

**Q: How do I integrate `SpreadORM` with a frontend framework?**  
A: You can integrate `SpreadORM` with any frontend framework by calling its methods within your component lifecycle methods or event handlers. For example, use `findMany` to populate data in a React component.

**Q: Can `SpreadORM` handle real-time updates from Google Sheets?**  
A: `SpreadORM` does not support real-time updates natively. To handle real-time updates, consider periodically polling the Google Sheet or using Google Sheets API triggers in combination with your application logic.

**Q: Is it possible to perform joins or complex queries with `SpreadORM`?**  
A: `SpreadORM` does not support complex queries or joins natively. For advanced querying, you may need to process and combine data after fetching it from multiple sheets or sources.

**Q: How can I contribute to `SpreadORM`?**  
A: Contributions are welcome! Please refer to the [CONTRIBUTING](CONTRIBUTING.md) guide for details on how to submit issues, propose features, or contribute code.

**Q: Where can I find more detailed examples or advanced usage scenarios?**  
A: Check the [Usage Examples](#usage-examples) section of the wiki for various scenarios. You can also explore the codebase and open issues or discussions for real-world use cases and solutions.
