_**# **Crud Operation for atlas** **_

// CREATE
    app.post('/create', async (req, res) => {
        const result = await collection.insertOne(req.body);
        res.send(result);
    });

    // READ
    app.get('/read', async (req, res) => {
        const documents = await collection.find({}).toArray();
        res.send(documents);
    });

    // UPDATE
    app.post('/update', async (req, res) => {
        const { id, ...updateData } = req.body;
        const result = await collection.updateOne({ _id: id }, { $set: updateData });
        res.send(result);
    });

    // DELETE
    app.post('/delete', async (req, res) => {
        const result = await collection.deleteOne({ _id: req.body.id });
        res.send(result);
    });

------------------------------------------------------------------------------------------------------------------------------------------

_**# **Import and Connection****_

const express = require('express');
const { MongoClient } = require('mongodb');
require('dotenv').config(); // Add this line to use dotenv

const app = express();

app.use(express.json());

// Use the environment variable for the connection URL
const url = process.env.MONGODB_URL; // Updated to use dotenv
const dbName = 'myDatabase';

const client = new MongoClient(url);

async function main() {
    await client.connect();
    console.log('Connected successfully to server');
    const db = client.db(dbName);
    const collection = db.collection('documents');

    // CRUD operations 
    // ...
}

main().catch(console.error);



