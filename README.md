#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class Edge {
public:
    int src, dest, weight;
};

class HospitalMST {
    int V;
    vector<Edge> edges;

public:
    HospitalMST(int vertices) {
        V = vertices;
    }

    void addConnection(int u, int v, int w) {
        edges.push_back({u, v, w});
    }

    int findParent(vector<int>& parent, int node) {
        if (parent[node] != node)
            parent[node] = findParent(parent, parent[node]);

        return parent[node];
    }

    void unionSet(vector<int>& parent,
                  vector<int>& rank, int u, int v) {

        int rootU = findParent(parent, u);
        int rootV = findParent(parent, v);

        if (rootU == rootV)
            return;

        if (rank[rootU] < rank[rootV])
            parent[rootU] = rootV;

        else if (rank[rootU] > rank[rootV])
            parent[rootV] = rootU;

        else {
            parent[rootV] = rootU;
            rank[rootU]++;
        }
    }

    void kruskalMST() {
        sort(edges.begin(), edges.end(),
             [](Edge a, Edge b) {
                 return a.weight < b.weight;
             });

        vector<int> parent(V);
        vector<int> rank(V, 0);

        for (int i = 0; i < V; i++)
            parent[i] = i;

        int totalCost = 0;
        int count = 0;

        cout << "\nMinimum Cost Hospital Connections:\n";

        for (auto edge : edges) {
            int u = findParent(parent, edge.src);
            int v = findParent(parent, edge.dest);

            if (u != v) {
                cout << edge.src << " - "
                     << edge.dest << " : "
                     << edge.weight << endl;

                totalCost += edge.weight;

                unionSet(parent, rank,
                         edge.src, edge.dest);

                count++;

                if (count == V - 1)
                    break;
            }
        }

        if (count != V - 1) {
            cout << "Network is not fully connected!\n";
            return;
        }

        cout << "\nTotal Minimum Connection Cost: "
             << totalCost << endl;
    }
};

int main() {

    HospitalMST hospital(7);

    // Hospital departments:
    // 0 = Emergency
    // 1 = ICU
    // 2 = Operation Theatre
    // 3 = Laboratory
    // 4 = Pharmacy
    // 5 = Radiology
    // 6 = Reception

    hospital.addConnection(0, 1, 4);
    hospital.addConnection(0, 3, 3);
    hospital.addConnection(1, 2, 5);
    hospital.addConnection(1, 4, 7);
    hospital.addConnection(3, 4, 2);
    hospital.addConnection(3, 5, 6);
    hospital.addConnection(4, 6, 4);
    hospital.addConnection(5, 6, 3);
    hospital.addConnection(2, 5, 8);

    hospital.kruskalMST();

    return 0;
}
