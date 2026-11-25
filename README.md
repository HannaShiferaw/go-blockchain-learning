# Go Blockchain Learning

I made a tiny blockchain in Go because I wanted to understand how one actually works. No outside packages, just Go.

Each block holds a payment from one person to another, and a hash that covers everything in the block. To add a block you have to do a bit of work first, which is the proof of work part. If anyone changes a payment later, the hash stops matching and the chain fails its check.

To try it, type go run . demo and it will show a small chain, check it, then mess with a copy to show how the check catches it.
