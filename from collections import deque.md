from collections import deque  
  
# Graph representation  
graph = {  
    'A': ['B', 'C'],  
    'B': ['D', 'E'],  
    'C': ['F'],  
    'D': [],  
    'E': ['F'],  
    'F': []  
}  
  
# BFS Algorithm  
def bfs(graph, start, goal):  
    visited = set()  
    queue = deque([[start]])  
  
    while queue:  
        path = queue.popleft()  
        node = path[-1]  
  
        if node == goal:  
            return path  
  
        if node not in visited:  
            visited.add(node)  
            for neighbor in graph[node]:  
                new_path = list(path)  
                new_path.append(neighbor)  
                queue.append(new_path)  
    return None  
  
  
# DFS Algorithm  
def dfs(graph, start, goal, path=[]):  
    path = path + [start]  
  
    if start == goal:  
        return path  
  
    for neighbor in graph[start]:  
        if neighbor not in path:  
            new_path = dfs(graph, neighbor, goal, path)  
            if new_path:  
                return new_path  
    return None  
  
  
# Input  
start = 'A'  
goal = 'F'  
  
print("BFS Path:", bfs(graph, start, goal))  
print("DFS Path:", dfs(graph, start, goal))  
