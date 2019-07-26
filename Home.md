노마드코더 아카데미: GraphQL로 영화 API 만들기 실습

[Graphql yoga](https://github.com/prisma/graphql-yoga)

**graphql이 해결할 수 있는 것**: 
* Over-fetching(쓸데없는 정보까지 받는 것)
* Under-fetching(REST에서 하나를 완성하려고 많은 소스를 요청하는 것)


nodemon: 파일 수정할때마다 서버 재시작해줌

yarn add babel-node --dev

graphql에서는 view나 url 같은게 보이지 않고 query, resolvers로 코딩함

schema.graphql에서 데이터 타입을 정해줌
ex) String!: string required

localhost:4000 -> playground

Query is like a JSON data. 항상 post로 보낸다. 서버가 받아야하기 때문.

