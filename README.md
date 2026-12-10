# campusNavigation
offline webpage to navigate college campus
1. dist[source] = 0; dist[v] = infinity for all other nodes v
2. Put all nodes in a priority queue keyed by dist
   (if "avoid stairs" is chosen, skip stair edges)
3. While the queue is not empty:
     u = node with the smallest dist; remove u from the queue
     if u == destination: stop
     for each neighbour v of u:
         if dist[u] + length(u, v) < dist[v]:
             dist[v] = dist[u] + length(u, v); previous[v] = u
4. Rebuild the path from destination to source using previous[]
5. Split path by floor; draw each part on its floor plan

