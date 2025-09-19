# Detect-a-Cycle-in-Graphs
package Graphs;

import java.util.*;

class DetectACycle {
    int first, second;
    DetectACycle(int first, int second) {
        this.first = first;
        this.second = second;
    }
}

public class DetectACyclee {

    public boolean checkForCycle(int src, int v, ArrayList<ArrayList<Integer>> adj, boolean[] vis) {
        vis[src] = true;
        Queue<DetectACycle> q = new LinkedList<>();
        q.add(new Pair(src, -1));

        while (!q.isEmpty()) {
            int node = q.peek().first;
            int parent = q.peek().second;
            q.remove();

            for (int adjacentNode : adj.get(node)) {
                if (!vis[adjacentNode]) {
                    vis[adjacentNode] = true;
                    q.add(new Pair(adjacentNode, node));
                }
                else if (parent != adjacentNode) {
                    return true;
                }
            }
        }
        return false;
    }

    public boolean isCycle(int v, ArrayList<ArrayList<Integer>> adj) {
        boolean[] vis = new boolean[v];
        for (int i = 0; i < v; i++) {
            if (!vis[i]) {
                if (checkForCycle(i, v, adj, vis)) return true;
            }
        }
        return false;
    }
}



