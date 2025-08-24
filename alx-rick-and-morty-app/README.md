# ALX Rick and Morty App

Next.js (TypeScript + ESLint + Tailwind) with Apollo Client connected to the Rick and Morty GraphQL API.

## Scripts
- `npm run dev` - start dev server
- `npm run build` - production build
- `npm run start` - run production server

## GraphQL Setup
- `graphql/apolloClient.ts` - Apollo Client with HttpLink + InMemoryCache
- `graphql/queries.ts` - Example GET_EPISODES query
- `pages/_app.tsx` - App wrapped in ApolloProvider
