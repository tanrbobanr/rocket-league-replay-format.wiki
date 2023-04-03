# Introduction

This documentation covers how to deserialize a replay file into readible data. It does *not* cover how to interpret that data. The below information is valid as of Rocket League version $\textcolor{#D6B97D}{\textsf{\small 2.23}}$.

A replay file is split into three main sections: the header, which includes some data about the match overall, the body, which is essentially just the complete network stream sent from the Psyonix servers to the client, and the footer, which contains data that is key to being able to successfully deserialize the body.

This documentation is split up into multiple sections:

<!-- 1. [Reading Bits and Bytes](#reading-bits-and-bytes) - Basics of a little endian bit stream.
2. [Types and Structures](#types-and-structures) - Details on how to deserialize the data types and data structures used throughout the replay.
    1. [Core Types](#core-types) - Core data types.
    2. [Basic Data Structures](#basic-data-structures) - Basic (non-attribute) data structures.
    3. [Advanced Data Structures (Attributes)](#advanced-data-structures-attributes) - Attribute data structures.
3. [Replay Deserialization - Basic Data](#replay-deserialization---step-1) - Basic structure of a replay file, and how to deserialize the header, beginning of the body, and the footer.
    1. [Deserializing the Header](#deserializing-the-header) - How to deserialize the header.
    2. [Deserializing the Body](#deserializing-the-body) - How to deserialize the beginning of the body.
    3. [Deserializing the Footer](#deserializing-the-footer) - How to deserialize the footer.
4. [Replay Deserialization - Network Stream Preparation](#replay-deserialization---network-stream-preparation) - Making preparations for the deserialization of the network stream.
    1. [Preparation of the Class Net Cache](#preparation-of-the-class-net-cache) - Updating the class net cache and modifying it to our needs.
    2. [Preparation of Miscellaneous Information](#preparation-of-miscellaneous-information) - Preparing various pieces of information that will be used later on.
5. [Replay Deserialization - Network Stream](#replay-deserialization---network-stream) - Deserializing the network stream.
    1. [Deserializing a New Actor](#deserializing-a-new-actor) - How to deserialize a new actor.
    2. [Deserializing a Deleted Actor](#deserializing-a-deleted-actor) - How to deserialize a deleted actor.
    3. [Deserializing an Updated Actor](#deserializing-an-updated-actor) - How to deserialize an updated actor.
5. [Hash Maps](#hash-maps) - Various hash maps used through the network stream deserialization process.
    1. [Object:SpawnTrajectory](#objectspawntrajectory) - A hash map of object names to their corresponding spawn trajectories.
    2. [Object:AttributeType](#objectattributetype) - A hash map of object names to their corresponding attribute types.
    3. [Class:ParentClass](#classparentclass) - A hash map of class names to their corresponding parent classes.
    4. [Object:Parent](#objectparent) - A hash map of object names to their corresponding parent object names.
6. [Unknowns](#unknowns) - A list of all currently unknown portions of the replay format.
7. [Acknowledgements](#acknowledgements) - Final acknowledgements. -->
