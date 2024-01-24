To deploy Kwil Docs to https://docs.kwil.com, you will need to follow these steps:

## Step 1: Join the Kwil Firebase organization.

Ask @KwilLuke to add you to our firebase organization.

## Step 2: Firebase CLI

[Download](https://firebaseopensource.com/projects/firebase/firebase-tools/#installation) Firebase CLI: 

```bash
npm install -g firebase-tools
```

## Step 3: Add our firebase project

First login to CLI:

```bash
firebase login
```

Select the `kwil-docs` project:

```bash
firebase use kwil-docs
```

## Step 4: Build Static Files

Build the docusaurus static files:

```bash
npm run build
```

## Step 5: Deploy to firebase:

```bash
firebase deploy
```


